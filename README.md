
# Python Installation Guide for Windows

A beginner-friendly, step-by-step guide to installing Python, using Windows PowerShell, installing packages with pip, managing dependencies, and running Python scripts.

**No prior programming experience is required.**

## Introduction

Python is a free, widely used programming language that supports a variety of applications, including:

- Artificial intelligence (AI)
- Data analysis
- Scientific research
- Automation
- Text-to-speech applications
- Legal and document processing
- General-purpose software development

You do not need to know how to write Python code to use many existing Python programs.

The purpose of this guide is to help individuals with little or no programming experience install Python, install the necessary packages, and run existing Python scripts on a Windows computer.

This tutorial uses **Windows PowerShell**, which comes preinstalled on standard Windows 10 and Windows 11 computers. No additional programming environment or terminal software is required.

---

## Step 1: Locate Windows PowerShell

Windows PowerShell is a command-line application that allows users to execute commands, install Python packages, and run Python scripts.

To locate Windows PowerShell:

1. Click the Windows Start button or Search icon.
2. Type `PowerShell` into the search bar.
3. Select **Windows PowerShell**.

<img src="Images/How_to_Find_Powershell_Image.png" alt="Locating Windows PowerShell using Windows Search" width="550">

You generally do not need to select **Run as Administrator** for the commands covered in this tutorial.

---

## Step 2: Open Windows PowerShell

After opening Windows PowerShell, a command-line window should appear similar to the image below.

<img src="Images/Powershell_Image.png" alt="Windows PowerShell command-line window" width="600">

The appearance of PowerShell may vary depending on your Windows version and system settings.

You may see a prompt similar to:

```powershell
PS C:\Users\YourName>
```

This indicates that PowerShell is ready to accept commands.

Commands can be typed manually or copied and pasted directly into the PowerShell window. Press **Enter** to execute a command.

---

## Step 3: Check Whether Python Is Already Installed

Before installing Python, check whether it is already available on your computer.

Enter the following command into PowerShell:

```powershell
python --version
```

<img src="Images/Check_Python_Version.png" alt="Command to check the installed Python version" width="700">

If Python is installed and configured correctly, PowerShell should display a version number similar to the following:

<img src="Images/Python_Version_Output.png" alt="Example of a successfully installed Python version" width="700">

For example:

```text
Python 3.13.5
```

Your Python version may differ from the example shown above.

If Python is already installed, you may skip the installation steps below, provided your installed version is compatible with the program you intend to run.

If Python is not recognized, or Windows opens the Microsoft Store instead, proceed to Step 4.

---

## Step 4: Download Python

Python is free to download and install.

Visit the official Python website:

**https://www.python.org/downloads/**

<img src="Images/Python_Homepage.png" alt="Official Python download website" width="850">

The Python website provides installation options for Windows, macOS, and Linux.

For this tutorial, select the appropriate Windows installation option.

### Which Python Version Should I Install?

Python is a continuously evolving programming language. New versions are released regularly to introduce features, improve performance, address security vulnerabilities, and fix software bugs.

Python generally maintains backward compatibility, meaning that many scripts written for earlier versions of Python 3 will continue to work on newer versions with little or no modification.

However, compatibility is not guaranteed. Occasionally, changes to Python or its third-party packages may require minor adjustments to older programs.

<img src="Images/Python_Release_Lifecycle.webp" alt="Python release versions and their support lifecycles" width="850">

*Example of the Python release and support lifecycle. This information changes over time as new versions are released.*

#### Understanding Python Release Status

| Release Status | Description |
|---|---|
| Feature | A future version currently under development. |
| Bugfix | A stable release receiving bug fixes and security updates. |
| Security | An older release primarily receiving security updates. |
| End-of-life | A release that no longer receives official updates or security fixes. |

#### General Recommendations

- If a Python program specifies a particular Python version, follow the developer's recommendations.
- Otherwise, select a stable, supported version of Python 3.
- Avoid experimental or pre-release versions unless specifically required.
- Avoid unsupported versions when possible.
- Be aware that some third-party packages may not immediately support the newest Python release.
- You do not need to upgrade Python every time a new version becomes available.

For most users, a recent, stable version of Python 3 will be sufficient to run a wide variety of existing Python programs.

Python is a living and evolving software ecosystem. Although newer releases are generally designed to maintain compatibility with existing Python 3 code, occasional compatibility issues are a normal part of software development.

For the most up-to-date information about supported Python versions, visit:

- [Official Python Downloads](https://www.python.org/downloads/)
- [Python Version Status](https://devguide.python.org/versions/)


### Windows Installation Options

Depending on the Python version, the official website may offer different installation options:

- The Python Install Manager
- A traditional standalone Windows installer

For simplicity, this tutorial demonstrates the traditional standalone Windows installer, where available.

Select the appropriate Windows installer for your computer. Most modern Windows computers use the 64-bit (x86-64) installer.

Once the installer has been downloaded, proceed to Step 5.


**Note:** The appearance of the Python download page and installation process may change over time as Python continues to evolve.

As an experienced Python developer, I sometimes find myself using a version of Python that is two or three releases behind the latest version, occasionally approaching or even reaching its end-of-life. This is not uncommon, particularly when working with established projects and third-party packages.

You do not need to install every new Python release as soon as it becomes available. Many existing Python programs continue to function across multiple Python versions with little or no modification.

However, it is generally recommended to use a supported Python version to ensure continued access to security updates, bug fixes, and compatibility with newer packages.

The important takeaway is that Python is a living, continuously evolving programming language and software ecosystem. You do not need to constantly upgrade Python to use it effectively.

---

## Step 5: Install Python

If you downloaded the traditional standalone Windows installer, locate the downloaded installation file and double-click it.

The Python installation window should appear similar to the image below.

<img src="Images/Installing_Python_Important_CheckMark.png" alt="Python installer showing the Add Python to PATH checkbox and Install Now option" width="650">

### IMPORTANT: Add Python to PATH

Before clicking **Install Now**, make sure the following checkbox is selected:

**Add python.exe to PATH**

This setting allows Windows PowerShell to locate and execute Python without requiring you to manually enter its installation directory.

1. Select the **Add python.exe to PATH** checkbox.
2. Click **Install Now**.
3. Wait for the installation to complete.
4. Close the installation window.

The exact wording and appearance of the installer may vary depending on the Python version.

**Note:** The Python Install Manager uses a different installation process and may not display this checkbox.

---

## Step 6: Verify Python Installation

After completing the installation, close any previously opened PowerShell windows and open a new Windows PowerShell window.

This allows PowerShell to recognize updated system settings.

Enter the following command:

```powershell
python --version
```

You should see an output similar to:

```text
Python 3.13.5
```

If the `python` command does not work, try:

```powershell
py --version
```

If either command displays an installed Python version, Python is accessible through PowerShell.

**Congratulations! You have successfully installed Python on your Windows computer.**

You are now ready to install Python packages and run Python programs.

---

## Step 7: Run Your First Python Script

Now that Python is installed, let's verify that your computer can successfully execute a Python script.

Python scripts are typically saved as files with the `.py` file extension.

For this tutorial, a simple Python script named `test.py` has been provided.

### Download the Test Script

Download the following file from this repository:

**[test.py](test.py)**

Click the file and use the **Download raw file** button to save it to your computer.

For simplicity, save the file in your Windows Downloads folder.

### Understanding the Python Script

The `test.py` file contains the following Python code:

```python
print ("Hello World... It depends...")
```

The `print()` function instructs Python to display a message on the screen.

This script does not require any additional Python packages or modules.

### Navigate to the Downloads Folder

Open Windows PowerShell and enter the following command:

```powershell
cd "$HOME\Downloads"
```

The `cd` command stands for **change directory**. It allows you to navigate between folders on your computer.

To view the files in your current folder, enter:

```powershell
dir
```

Verify that `test.py` appears in the list of files.

If you saved the file in a different folder, navigate to that folder instead.

### Run the Python Script

Enter the following command into PowerShell:

```powershell
python test.py
```

Press **Enter** to execute the script.

You should see the following output:

```text
Hello World... It depends...
```

If your computer uses the `py` command instead of `python`, you can also execute the script using:

```powershell
py test.py
```

**Congratulations! You have successfully executed your first Python script.**

You have now verified that:

- Python is installed on your computer.
- Python is accessible through Windows PowerShell.
- You can navigate to a folder containing a Python script.
- You can execute a Python script and view its output.

You do not need to understand how to write Python code to execute existing Python programs.

In the following sections, we will explore how to install additional Python packages and modules that provide more advanced functionality.

---


## Additional Resources

- [Official Python Website](https://www.python.org/)
- [Python Downloads](https://www.python.org/downloads/)
- [Official Python Documentation](https://docs.python.org/3/)
- [Python Package Index (PyPI)](https://pypi.org/)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)

---

*This guide is intended as an introductory educational resource for individuals with little or no programming experience. Screenshots, installation procedures, and software versions may change over time.*
