# organizer_folders_pro
# Smart File Organizer Pro 🚀

A modern, fast, and lightweight desktop utility built with Python and CustomTkinter to automatically sort and organize cluttered directories into clean, categorized folders.

## ✨ Key Features
- **Multi-Folder Queue:** Select and organize multiple directories in a single batch.
- **Smart Categorization:** Automatically sorts files into *Images, Documents, Videos, Audio, Archives, Programs,* and *Code*.
- **Subfolder Scanning:** Optional deep-scan mode to pull and organize files from nested folders.
- **Auto-Cleanup:** Option to automatically remove empty folders after sorting.
- **Safe Conflict Handling:** Automatically renames duplicate files (e.g., `file_1.pdf`) to prevent overwriting data.
- **Modern UI & Themes:** Features a sleek sidebar, live activity logs, progress bar, and Dark/Light mode switching.

---

## 💻 How to Use (EXE Version - For End Users)
1. Double-click **`SmartFileOrganizer.exe`** to launch the application (No Python installation required).
2. Click **`+ Add Folder`** on the left sidebar to select one or more folders you want to organize.
3. Choose your preferred options from the sidebar:
   - *Include Subfolders:* Organizes files inside sub-directories too.
   - *Group 'Others':* Moves unrecognized file types into an `Others` folder.
   - *Delete Empty Dirs:* Cleans up empty folders left behind.
4. Click the green **`START ORGANIZING`** button and monitor the live progress bar and logs.

---

## 🛠️ How to Build from Source (For Developers)
If you are running the `.py` source code directly:

1. **Install Dependencies:**
   ```bash
   pip install customtkinter pyinstaller
   ```

2. **Run the Script:**
   ```bash
   python organizer.py
   ```

3. **Compile to Standalone EXE:**
   Ensure `app_icon.ico` is in the same directory, then run:
   ```bash
   pyinstaller --noconsole --onefile --icon="app_icon.ico" --add-data "app_icon.ico;." --name="SmartFileOrganizer" organizer.py
   ```

## ⚠️ Notes
- Always ensure you do not select system directories (such as `C:\Windows` or `Program Files`) to avoid disrupting operating system files.
