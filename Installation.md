# Installation

You can install File Noter using either the provided installer (recommended for most users) or by manually configuring the system using the executable or Python script (advanced).

**Important:** Both methods require **Administrator privileges** to modify the Windows Registry for context menu integration. Please be careful when modifying the registry. Backing up your registry beforehand is recommended if you are unsure.

## Option 1: Using the Installer (Recommended)

This is the simplest method using the setup wizard.

1.  **Download:** Go to the [Latest Release page](https://github.com/JuuzouTem/FileNoter/releases/latest) and download the `.zip` archive (e.g., `FileNoter_Lastest.Version_setup.zip`).
2.  **Extract:** Extract the contents of the downloaded `.zip` file using an archive manager like WinRAR, 7-Zip, or the Windows built-in extractor. You will find `setup.exe` inside.
3.  **Run Setup:** Double-click the extracted `setup.exe` file.
4.  **Administrator Privileges:** When prompted by User Account Control (UAC), click **Yes** to allow the application to make changes. This is necessary for context menu integration.
5.  **Follow Wizard:**
    *   Select your preferred language.
    *   Choose the installation destination folder.
    *   Optionally, create a desktop shortcut.
    *   Click **Install**.
6.  **Complete:** Wait for the installation process to finish.

File Noter is now installed and ready to use.

## Option 2: Manual Installation (Advanced)

This method involves manually placing the program files and editing Windows Registry files. Choose based on whether you prefer using the pre-compiled executable or the Python script.

### 2.A: Manual Setup using the Executable (`FileNoter.exe`)

1.  **Download:** Obtain `FileNoter.exe` and the necessary `.reg` files (e.g., `add_note.reg`, `view_note.reg`, `add_note_folder.reg`, `view_note_folder.reg`) from the project source or a release package.
2.  **Place Executable:** Move `FileNoter.exe` to a stable, permanent location on your computer (e.g., `C:\Program Files\FileNoter\`). Do not place it somewhere temporary like your Downloads folder.
3.  **Edit Registry Files:**
    *   Open **each** `.reg` file with a text editor (like Notepad).
    *   Find all instances of a placeholder path (e.g., `"your_folder_location"` or a similar example path).
    *   Replace these placeholders with the **full, absolute path** to where you placed `FileNoter.exe`.
    *   **Crucially:** Use **double backslashes (`\\`)** as path separators within the `.reg` file. For example, if the path is `C:\Program Files\FileNoter\FileNoter.exe`, it should look like `"C:\\Program Files\\FileNoter\\FileNoter.exe"` within the `.reg` file command line (e.g., `@="\"C:\\Program Files\\FileNoter\\FileNoter.exe\" --add \"%1\""`).
    *   Save the changes to **each** `.reg` file.
4.  **Apply Registry Changes:**
    *   Double-click the first edited `.reg` file.
    *   Approve the User Account Control (UAC) prompt (click **Yes**).
    *   Confirm the Registry Editor warning (click **Yes**).
    *   Click **OK** on the success message.
    *   Repeat this step for **all other** edited `.reg` files.

### 2.B: Manual Setup using the Python Script (`file_noter.py`)

1.  **Prerequisites:** Ensure Python is installed on your system. Using `pythonw.exe` (usually included with standard Python installs) is recommended to prevent console windows from appearing during use.
2.  **Download:** Obtain `file_noter.py` and the necessary `.reg` files.
3.  **Place Script:** Move `file_noter.py` to a stable, permanent location (e.g., `C:\Scripts\FileNoter\`).
4.  **Edit Registry Files:**
    *   Open **each** `.reg` file with a text editor.
    *   Locate the command lines that execute the script (they will reference `pythonw.exe` or `python.exe` and `file_noter.py`).
    *   Replace the placeholder path to `pythonw.exe` (or `python.exe`) with the **full, absolute path** to your Python executable. Use **double backslashes (`\\`)**.
    *   Replace the placeholder path to `file_noter.py` with the **full, absolute path** to where you placed the script. Use **double backslashes (`\\`)**.
    *   Example line structure: `@="\"C:\\Path\\To\\Python\\pythonw.exe\" \"C:\\Path\\To\\Script\\file_noter.py\" --add \"%1\""`
    *   Save the changes to **each** `.reg` file.
5.  **Apply Registry Changes:**
    *   Follow the same steps as in section 2.A, step 4 (double-click each `.reg` file, approve UAC and Registry prompts).