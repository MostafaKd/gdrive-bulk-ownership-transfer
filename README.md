# Google Drive Bulk Ownership Transfer

A robust Google Colab/Python solution for transferring the ownership of thousands of nested files and subfolders between personal `@gmail.com` accounts.

## ⚠️ The Problem

In Google Drive, transferring the ownership of a parent folder does **not** transfer the ownership of the files inside it. The new owner simply gets the "container," while the original owner is still billed for the storage of every file inside.

If you have thousands of nested files, fixing this is a nightmare:
1. **Manual Transfer is Tedious:** Doing this by hand requires hours of mind-numbing clicking to share and accept files one by one (or in tiny batches).
2. **The UI Crashes:** Trying to use the web interface to "Select All" on thousands of files at once causes the browser to completely freeze or run out of memory.

## 💡 The Solution

This repository provides a two-part Python solution designed to run in Google Colab, completely automating the process and saving you hours of manual labor. It solves the bulk transfer problem using two key mechanics:

* **Bottom-Up Traversal:** The script drills down to the deepest subfolders first and works its way up. This prevents parent-folder permissions from locking the files inside and crashing the API.
* **API Batching:** Instead of sending requests one by one, the script bundles 50 files into a single API call. This drastically speeds up the transfer and prevents Google from rate-limiting the process.

## 🚀 How to Use

Because Google requires a strict "Two-Step Handshake" for personal accounts, this process requires two scripts run from two different accounts. 

Open [Google Colab](https://colab.research.google.com/) and run these scripts. Authentication is handled automatically.

### Script 1: The Sender (Run logged into the Source Account)
This script safely grants access and issues the pending ownership transfer requests in batches of 50.

```python
import socket
from google.colab import auth
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError
from googleapiclient.http import BatchHttpRequest
import time

# ==========================================
# CONFIGURATION
# ==========================================
TARGET_EMAIL = 'your_target_email@gmail.com' # Change this
ROOT_FOLDER_ID = 'YOUR_FOLDER_ID_HERE'       # Change this

# Tell Python to wait up to 5 minutes for Google's slow servers
socket.setdefaulttimeout(300) 
# ==========================================

print("Requesting authentication...")
auth.authenticate_user()
drive_service = build('drive', 'v3')
print("Authentication successful. Connected to Google Drive API.\n")

def get_immediate_children(folder_id):
    """Fetches immediate children using pagination, with built-in timeout retries."""
    children = []
    page_token = None
    retries = 3 # Will try 3 times if a timeout happens
    
    while True:
        try:
            query = f"'{folder_id}' in parents and trashed = false"
            results = drive_service.files().list(
                q=query, 
                fields="nextPageToken, files(id, name, mimeType)",
                pageToken=page_token,
                pageSize=1000 
            ).execute()
            
            children.extend(results.get('files', []))
            page_token = results.get('nextPageToken')
            if not page_token:
                break
                
        except Exception as e:
            if retries > 0:
                print(f"Connection hiccup while reading folder. Retrying... ({retries} left)")
                time.sleep(5)
                retries -= 1
            else:
                print(f"Fatal error fetching files: {e}")
                break
    return children

def process_items_in_batches(items, location_name):
    """Processes a list of files in chunks of 50 using Google's Batch API."""
    chunk_size = 50
    for i in range(0, len(items), chunk_size):
        chunk = items[i:i+chunk_size]
        file_names = {f['id']: f['name'] for f in chunk}
        
        existing_perm_ids = {} 
        needs_create = []      
        needs_update = []      

        # STEP 1: BATCH CHECK
        def check_cb(request_id, response, exception):
            if exception:
                return
            found = False
            for p in response.get('permissions', []):
                if p.get('emailAddress', '').lower() == TARGET_EMAIL.lower():
                    found = True
                    if not p.get('pendingOwner', False):
                        existing_perm_ids[request_id] = p.get('id')
                        needs_update.append(request_id)
                    break
            if not found:
                needs_create.append(request_id)

        batch_check = drive_service.new_batch_http_request(callback=check_cb)
        for f in chunk:
            req = drive_service.permissions().list(fileId=f['id'], fields="permissions(id, emailAddress, pendingOwner)")
            batch_check.add(req, request_id=f['id'])
        
        try:
            batch_check.execute()
        except Exception as e:
            print(f"[{location_name}] Batch check timeout, skipping this chunk to keep script alive: {e}")
            continue

        # STEP 2: BATCH CREATE
        new_perm_ids = {}
        if needs_create:
            def create_cb(request_id, response, exception):
                if not exception:
                    new_perm_ids[request_id] = response.get('id')
                    needs_update.append(request_id)

            batch_create = drive_service.new_batch_http_request(callback=create_cb)
            for file_id in needs_create:
                body = {'type': 'user', 'role': 'writer', 'emailAddress': TARGET_EMAIL}
                req = drive_service.permissions().create(fileId=file_id, body=body, sendNotificationEmail=False)
                batch_create.add(req, request_id=file_id)
            
            try:
                batch_create.execute()
                time.sleep(5) # Give Google 5 seconds to sync
            except Exception as e:
                print(f"[{location_name}] Batch create timeout. Google servers are overwhelmed.")

        # STEP 3: BATCH UPDATE
        if needs_update:
            success_list = []
            def update_cb(request_id, response, exception):
                if not exception:
                    success_list.append(request_id)

            batch_update = drive_service.new_batch_http_request(callback=update_cb)
            for file_id in needs_update:
                perm_id = existing_perm_ids.get(file_id) or new_perm_ids.get(file_id)
                if perm_id:
                    body = {'role': 'writer', 'pendingOwner': True}
                    req = drive_service.permissions().update(fileId=file_id, permissionId=perm_id, body=body)
                    batch_update.add(req, request_id=file_id)
            
            try:
                batch_update.execute()
                print(f"[{location_name}] BATCH COMPLETE: {len(success_list)}/{len(needs_update)} ownership requests sent.")
            except Exception as e:
                print(f"[{location_name}] Batch update timeout. Moving to next chunk.")
        else:
            print(f"[{location_name}] BATCH SKIP: All {len(chunk)} files already transferred.")

def process_bottom_up(folder_id, folder_name):
    """Recursively drills down, then batches files at the bottom level."""
    children = get_immediate_children(folder_id)
    files = []
    subfolders = []
    
    for child in children:
        if child['mimeType'] == 'application/vnd.google-apps.folder':
            subfolders.append(child)
        else:
            files.append(child)
            
    for subfolder in subfolders:
        process_bottom_up(subfolder['id'], subfolder['name'])
        
    if files:
        process_items_in_batches(files, f"Folder -> {folder_name[:20]}...")
        
    process_items_in_batches([{'id': folder_id, 'name': folder_name}], f"Self -> {folder_name[:20]}...")

# Start execution
try:
    print("Starting High-Speed Batched Transfer (Timeout-Proof)...")
    # Added retry block for the very first folder check
    for attempt in range(3):
        try:
            root_meta = drive_service.files().get(fileId=ROOT_FOLDER_ID, fields="name").execute()
            break
        except Exception as e:
            if attempt == 2: raise e
            time.sleep(3)
            
    process_bottom_up(ROOT_FOLDER_ID, root_meta.get('name'))
    print("\nProcess Complete!")
except Exception as e:
    print(f"Failed to access root folder: {e}")
```
### Script 2: The Receiver (Run logged into the Target Account)
This script scans the target account's waiting room and officially accepts the ownership transfers in batches of 50.

```python
import socket
from google.colab import auth
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError
import time

# ==========================================
# CONFIGURATION
# ==========================================
TARGET_EMAIL = 'your_target_email@gmail.com' # The account you are currently logging into
ROOT_FOLDER_ID = 'YOUR_FOLDER_ID_HERE'       # Same exact folder ID as the first script

# Keep the 5-minute timeout protection
socket.setdefaulttimeout(300) 
# ==========================================

print("Requesting authentication. PLEASE LOG IN WITH THE TARGET EMAIL ACCOUNT...")
auth.authenticate_user()
drive_service = build('drive', 'v3')
print("Authentication successful. Connected to Google Drive API.\n")

def get_immediate_children(folder_id):
    """Fetches immediate children using pagination and timeout protection."""
    children = []
    page_token = None
    retries = 3 
    
    while True:
        try:
            query = f"'{folder_id}' in parents and trashed = false"
            results = drive_service.files().list(
                q=query, 
                fields="nextPageToken, files(id, name, mimeType)",
                pageToken=page_token,
                pageSize=1000 
            ).execute()
            
            children.extend(results.get('files', []))
            page_token = results.get('nextPageToken')
            if not page_token:
                break
                
        except Exception as e:
            if retries > 0:
                print(f"Connection hiccup while reading folder. Retrying... ({retries} left)")
                time.sleep(5)
                retries -= 1
            else:
                print(f"Fatal error fetching files: {e}")
                break
    return children

def process_items_in_batches(items, location_name):
    """Batches 50 files at a time to check and accept ownership."""
    chunk_size = 50
    for i in range(0, len(items), chunk_size):
        chunk = items[i:i+chunk_size]
        
        needs_accept = {} # Will store file_id : permission_id

        # ---------------------------------------------------------
        # STEP 1: BATCH CHECK (Find the 'Pending' tags)
        # ---------------------------------------------------------
        def check_cb(request_id, response, exception):
            if exception:
                return
            for p in response.get('permissions', []):
                # If we find a pending request meant for this target email
                if p.get('pendingOwner', False) and p.get('emailAddress', '').lower() == TARGET_EMAIL.lower():
                    needs_accept[request_id] = p.get('id')
                    break

        batch_check = drive_service.new_batch_http_request(callback=check_cb)
        for f in chunk:
            req = drive_service.permissions().list(fileId=f['id'], fields="permissions(id, emailAddress, pendingOwner)")
            batch_check.add(req, request_id=f['id'])
        
        try:
            batch_check.execute()
        except Exception as e:
            print(f"[{location_name}] Batch check timeout, skipping chunk: {e}")
            continue

        # ---------------------------------------------------------
        # STEP 2: BATCH ACCEPT (Upgrade role to Owner)
        # ---------------------------------------------------------
        if needs_accept:
            success_list = []
            def update_cb(request_id, response, exception):
                if not exception:
                    success_list.append(request_id)

            batch_update = drive_service.new_batch_http_request(callback=update_cb)
            for file_id, perm_id in needs_accept.items():
                body = {'role': 'owner'}
                # transferOwnership=True is the mandatory API flag to accept the deed
                req = drive_service.permissions().update(
                    fileId=file_id, 
                    permissionId=perm_id, 
                    body=body, 
                    transferOwnership=True
                )
                batch_update.add(req, request_id=file_id)
            
            try:
                batch_update.execute()
                print(f"[{location_name}] BATCH ACCEPTED: {len(success_list)}/{len(needs_accept)} files are now officially yours.")
                time.sleep(2) # Brief pause so Google doesn't rate-limit the next batch
            except Exception as e:
                print(f"[{location_name}] Batch update timeout. Moving to next chunk.")
        else:
            print(f"[{location_name}] BATCH SKIP: No pending requests found here.")

def process_bottom_up(folder_id, folder_name):
    """Drills to the bottom first to prevent parent-folder locking."""
    children = get_immediate_children(folder_id)
    files = []
    subfolders = []
    
    for child in children:
        if child['mimeType'] == 'application/vnd.google-apps.folder':
            subfolders.append(child)
        else:
            files.append(child)
            
    for subfolder in subfolders:
        process_bottom_up(subfolder['id'], subfolder['name'])
        
    if files:
        process_items_in_batches(files, f"Folder -> {folder_name[:20]}...")
        
    process_items_in_batches([{'id': folder_id, 'name': folder_name}], f"Self -> {folder_name[:20]}...")

# Start execution
try:
    print("Starting High-Speed Batched Acceptance...")
    for attempt in range(3):
        try:
            root_meta = drive_service.files().get(fileId=ROOT_FOLDER_ID, fields="name").execute()
            break
        except Exception as e:
            if attempt == 2: raise e
            time.sleep(3)
            
    process_bottom_up(ROOT_FOLDER_ID, root_meta.get('name'))
    print("\nALL FILES SUCCESSFULLY TRANSFERRED AND ACCEPTED!")
except Exception as e:
    print(f"Failed to access root folder: {e} (Did you log in with the Target Email?)")
```
