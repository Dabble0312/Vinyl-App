# Python Script Runner App

A macOS background application that runs your Python script with a simple On/Off toggle in the menu bar.

## Features

- **No GUI window** - Runs silently in the background
- **Menu bar icon** - Simple ⚡ icon in your Mac's menu bar
- **On/Off toggle** - Click to start or stop your Python script
- **Easy setup** - Just place your script and configure one line

## Installation & Setup

### Step 1: Install PyObjC (for menu bar support)

Your friend needs to install the PyObjC package on their Mac:

```bash
pip install pyobjc
```

### Step 2: Place the Python Script

1. Copy `PythonScriptRunner.app` to any folder on your Mac
2. Place your Python script (e.g., `myscript.py`) in the **same folder** as the `.app` bundle

### Step 3: Configure the Script Name

Open `PythonScriptRunner.app/Contents/MacOS/launcher` in a text editor and change this line:

```python
SCRIPT_NAME = "your_script.py"  # Change this to your actual script filename
```

For example:
```python
SCRIPT_NAME = "myscript.py"
```

### Step 4: Run the App

Double-click `PythonScriptRunner.app` to launch it. You'll see a ⚡ icon appear in your menu bar.

## Usage

1. **Click the ⚡ icon** in the menu bar
2. Select **"Turn ON"** to start your Python script
3. The status will show **"Status: ON"**
4. Select **"Turn OFF"** to stop the script
5. Select **"Quit"** to close the app (this will also stop the script if running)

## File Structure

```
your-folder/
├── PythonScriptRunner.app/
│   └── Contents/
│       ├── Info.plist
│       └── MacOS/
│           └── launcher
└── your_script.py          <- Your friend's Python script goes here
```

## Troubleshooting

### App doesn't show menu bar icon
- Make sure PyObjC is installed: `pip install pyobjc`
- Try running from terminal: `./PythonScriptRunner.app/Contents/MacOS/launcher`

### Script not found error
- Ensure your Python script is in the same folder as the `.app` bundle
- Check that `SCRIPT_NAME` in the launcher matches your script filename exactly

### Script won't run
- Make sure the script has valid Python syntax
- Check if your script requires any specific Python packages
- Try running the script directly first: `python3 your_script.py`

## Notes

- The app runs your script using the system's default `python3`
- If your script requires specific packages, make sure they're installed in the user's environment
- The app will gracefully stop your script when you turn it off or quit the app
