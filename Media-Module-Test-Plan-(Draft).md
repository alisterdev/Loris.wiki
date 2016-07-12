## Media Module Test Plan

### 📄 Overview  

Media module allows users to upload, browse and edit media files associated with a specific timepoint in Loris.

### 🔒 Permissions  

In order to use media module user might need one or both of the following permissions:

1. **"media_read"** - gives user a read-only access to media module (file browsing only)
2. **"media_write"** - gives user a write access to media module (file uploading, editing and deletion)

>**Note**: superusers have the aforementioned permissions by default

### 💯 Features  

1. **Browse** a list of uploaded files and related information
2. **Edit** meta information about videos with exclusion of timepoint related data (PSCID, Visit Label and Instrument)
3. **Upload** new videos associated to a specific timepoint
  - PSCID, Visit Label and Instrument are required fields for all uploaded files
  - File name should always start with [PSCID]_[Visit Label]_[Instrument]
4. **Delete** videos. Deleting video hides it from the frontend, but preserves a copy in the database.

---

### 💻 Testing Procedure 

1. Run associated SQL patch to create tables and add _Media_ module under _Clinical_ section in Loris.
2. Testing with no permissions
   - Access the module with a regular user (without superuser permissions)
   - By default the access to module should be denied
3. Testing with read-only permission
   - Add read permission to the aforementioned user
   - Media module should be accessible and only present with **one** tab (Browse) with an empty datatable
4. Testing with write-permission
   - Add write permission
   - Media module should now have **two** tabs (Browse) and (Upload)
   - Clicking on Upload tab should hide the data table and display a form with the following fields: PSCID, Visit Label, Instrument, For Site, Data of Administration, Comments, File to Upload.
5. Testing file upload
   - Click 👉 **Upload File** button
      - A popup should prompt you to select a **PSCID** as it is a required field ❌ 
   - Select PSCID and click 👉  **Upload file** button again
      - A popup should prompt you to select a **Visit Label** as it is a required field ❌ 
   - Select Visit Label and click 👉  "Upload file" again
      - A popup should prompt you to select a **Instrument** as it is a required field ❌ 
   - Select Instrument and click 👉  "Upload file" again
      - A popup should prompt you to select a **File to upload** as it is a required field ❌ 
   - Click on 👉 **Browse** button and a select a file from your file system
      - Note: it is suggested to try different file types and sizes (e.g pdf, mp4, mov, jpg, doc, etc)
   - After you selected the file click on **Upload File** one more time
   - 
6. Test file data table
7. Test file edit
8. Test links to instrument list
9. Test filters