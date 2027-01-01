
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

**Fun Fact:** The Python programming language was not named after the snake! Its creator, Guido van Rossum, named it after *Monty Python's Flying Circus*, a British comedy television series that originally aired from 1969 to 1974.

If you have never experienced Monty Python's humor, I highly recommend watching *Monty Python and the Holy Grail* (1975), a classic comedy that follows King Arthur and his knights on their rather unconventional quest for the Holy Grail.

Programming does not always have to be serious!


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

<img src="Images/Python_Homepage.png" alt="Official Python download website showing the standalone Windows installer option" width="850">

### Download the Standalone Windows Installer

For this tutorial, we will use the traditional standalone Windows installer rather than the Python Install Manager.

1. Locate the text immediately below the yellow **Download Python install manager** button.
2. Click the Python version link next to **Or get the standalone installer for Python**.
3. Save the installation file to your computer.

**Important:** Select the standalone installer link, not the yellow Python Install Manager button.

The Python version displayed in the screenshot is an example. The version available for download may change as new Python releases become available.

If the standalone installer is not displayed, visit the [Python Releases for Windows](https://www.python.org/downloads/windows/) page to locate an appropriate installer, where available.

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

### Troubleshooting: Python Is Not Recognized

If neither `python --version` nor `py --version` works, Python may not have been installed correctly, or Windows may not know where to locate the Python executable.

One common cause is forgetting to select the **Add python.exe to PATH** checkbox during installation.

If you used the traditional standalone Windows installer:

1. Locate and run the original Python installer again.
2. Select **Modify**.
3. Click **Next** to access the advanced installation options.
4. Select **Add Python to environment variables**.
5. Complete the installation process.
6. Close all previously opened PowerShell windows.
7. Open a new Windows PowerShell window.

Try the following command again:

```powershell
python --version
```

If Python displays a version number, the issue has been resolved.

If Python is still not recognized, consider restarting your computer or reinstalling Python using the instructions in Step 5.

**Note:** The exact wording and available options may vary depending on your Python version and installation method.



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

## Step 8: Installing Python Packages Using pip

Python includes many built-in features. However, more advanced Python programs often require additional packages (sometimes referred to as libraries or modules) to perform specific tasks.

For example:

| Package | Common Use |
|---|---|
| `requests` | Accessing websites and online services |
| `pandas` | Working with tables and datasets |
| `numpy` | Numerical and scientific calculations |
| `matplotlib` | Creating graphs and visualizations |
| `openpyxl` | Reading and writing Excel files |
| `gTTS` | Converting text into speech |
| `beautifulsoup4` | Extracting information from websites |

These packages can be installed using **pip**, Python's package installer.

### Verify pip Is Installed

Pip is generally included with standard Python installations.

To verify that pip is available, open Windows PowerShell and enter:

```powershell
python -m pip --version
```

If pip is installed, PowerShell will display its version and installation location.

### Install a Python Package

To install a package, use the following command:

```powershell
python -m pip install requests
```

This command downloads and installs the `requests` package and any required dependencies.

An internet connection is generally required when installing packages.

### Install Multiple Python Packages

Multiple packages can be installed using a single command:

```powershell
python -m pip install requests pandas numpy
```

You do not need to install every package listed in this tutorial. Only install the packages required by the Python program you intend to run.

### Using pip Directly

You may also encounter installation instructions written as:

```powershell
pip install requests
```

Both approaches are commonly used. However, this tutorial primarily uses `python -m pip` because it helps ensure that packages are installed for the Python interpreter being used.

If your computer uses `py` instead of `python`, you can use:

```powershell
py -m pip install requests
```

---

## Step 9: Common pip Commands and Installing Requirements

The following commands are commonly used when working with Python packages.

### Update pip

```powershell
python -m pip install --upgrade pip
```

### View Installed Packages

```powershell
python -m pip list
```

This displays the Python packages currently installed in the active Python environment and their version numbers.

### View Information About a Specific Package

```powershell
python -m pip show requests
```

### Update an Existing Package

```powershell
python -m pip install --upgrade requests
```

### Uninstall a Package

```powershell
python -m pip uninstall requests
```

### Install Packages from a requirements.txt File

Many Python projects on GitHub include a file named `requirements.txt`.

This file contains a list of Python packages required to run the program. It may also specify particular package versions to maintain compatibility.

An example `requirements.txt` file might contain:

```text
requests
pandas
numpy
```

Rather than installing each package individually, you can install all the required packages using a single command.

First, navigate to the folder containing the `requirements.txt` file using PowerShell.

Then execute:

```powershell
python -m pip install -r requirements.txt
```

Pip will read the file and install the listed packages and their required dependencies.

This is one of the most common methods of installing dependencies for Python projects downloaded from GitHub.

### Common Error: ModuleNotFoundError

When running a Python script, you may occasionally encounter an error similar to:

```text
ModuleNotFoundError: No module named 'requests'
```

This generally indicates that a required Python module is not installed in the Python environment being used.

In this example, the issue may be resolved by installing the missing package:

```powershell
python -m pip install requests
```

Then attempt to run the Python script again.

Note that a module's name is not always identical to its package installation name. When available, follow the installation instructions provided by the software developer.

### Important Considerations

- Only install packages and run scripts from sources you trust.
- Follow the installation instructions provided by the software developer.
- Some Python programs require specific versions of Python or its packages.
- You do not need to continuously update every installed package.
- More advanced projects may recommend using virtual environments to isolate their dependencies.

---

## Quick Reference: Python and PowerShell Commands

| Command | Purpose |
|---|---|
| `python --version` | Check the installed Python version |
| `python -m pip --version` | Check the installed pip version |
| `pwd` | Display the current folder location |
| `dir` | List files and folders |
| `cd "FolderPath"` | Navigate to another folder |
| `cd ..` | Navigate to the parent folder |
| `python test.py` | Execute a Python script |
| `python -m pip install requests` | Install a Python package |
| `python -m pip install requests pandas` | Install multiple packages |
| `python -m pip list` | List installed packages |
| `python -m pip show requests` | Display package information |
| `python -m pip install --upgrade pip` | Update pip |
| `python -m pip install --upgrade requests` | Update a package |
| `python -m pip uninstall requests` | Uninstall a package |
| `python -m pip install -r requirements.txt` | Install project dependencies |

---

## Congratulations!

You have now learned how to:

- Locate and use Windows PowerShell.
- Download and install Python.
- Verify your Python installation.
- Navigate folders using PowerShell.
- Execute Python scripts.
- Install and manage Python packages.
- Install dependencies using a requirements.txt file.

These fundamental skills will allow you to run many existing Python programs without requiring prior programming experience.

Python is a powerful and continuously evolving software ecosystem. You do not need to become a programmer to benefit from the tools that other developers have created.

---

## Important Note: Sharing Python Scripts and Email Security

Python scripts (`.py` files) contain executable code. When Python is installed on a Windows computer, these files can be executed using Python and may also be launched by double-clicking them, depending on the Windows file association settings.

Because Python scripts can execute commands, modify files, access data, and perform other operations, many email providers, corporate email systems, and institutional security systems may automatically block, remove, or quarantine `.py` attachments.

This does not necessarily mean that the Python script is malicious. These restrictions are often part of standard cybersecurity policies.

### Sharing Python Scripts Using ZIP Files

Where permitted by your organization's security policies, Python scripts can be shared inside a compressed ZIP folder.

Windows includes built-in functionality for creating ZIP files. No additional software is required.

1. Locate the Python script or folder you wish to share.
2. Right-click the file or folder.
3. Select **Compress to ZIP file** or **Send to > Compressed (zipped) folder**, depending on your Windows version.
4. Windows will create a `.zip` file containing the selected files.
5. Share the ZIP file using an approved file-sharing method.

The recipient can right-click the ZIP file and select **Extract All** to access its contents.

Some email security systems also inspect ZIP files and may block archives containing executable scripts. If this occurs, consider using an approved file-sharing service or sharing a link to a GitHub repository.

Do not attempt to circumvent organizational cybersecurity policies.

### Python Script Safety

- Only download and execute Python scripts from trusted sources.
- Do not execute unexpected Python scripts received through email.
- Review the documentation and source code when possible.
- Avoid running Python scripts with administrator privileges unless necessary.
- Remember that Python scripts can perform operations on your computer, just like other executable software.

Python is a powerful tool, but executable code should always be handled responsibly.

---

## Additional Resources

- [Official Python Website](https://www.python.org/)
- [Python Downloads](https://www.python.org/downloads/)
- [Official Python Documentation](https://docs.python.org/3/)
- [Python Package Index (PyPI)](https://pypi.org/)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)

---

*This guide is intended as an introductory educational resource for individuals with little or no programming experience. Screenshots, installation procedures, and software versions may change over time.*

---

## AI Assistance and Acknowledgment

This tutorial was developed with the assistance of artificial intelligence (AI), combined with my own experience in Python programming, software development, and scientific computing.

AI was used to assist with organizing the tutorial, drafting explanations, identifying commonly used Python and pip commands, and improving accessibility for individuals with little or no programming experience.

Even as an experienced Python developer, I learned additional information while creating this tutorial, including useful pip commands, package management options, and changes to the Python installation process.

This illustrates how AI can complement existing knowledge and experience, rather than simply replace them. Regardless of our level of expertise, there is always an opportunity to learn something new.

While care has been taken to provide accurate information, Python and its associated software ecosystem continue to evolve. Readers are encouraged to consult official documentation when necessary.

---


## Author and Contact Information

**M. Joseph Tomlinson IV, Ph.D.**

My professional interests include bioinformatics, scientific computing, artificial intelligence, software development, intellectual property, and the practical application of technology across different disciplines.

This tutorial was created to help lower the technical barriers associated with using Python-based software, particularly for individuals without a programming background.

Questions, suggestions, corrections, and recommendations for improving this tutorial are welcome.

- **GitHub:** [github.com/mjtiv](https://github.com/mjtiv)
- **Email:** [mjtiv@udel.edu](mailto:mjtiv@udel.edu)
- **LinkedIn:** [M. Joseph Tomlinson IV, Ph.D.](https://www.linkedin.com/in/m-joseph-tomlinson-iv-ph-d-14373b78/)

Users are also welcome to submit an issue through this GitHub repository if they encounter errors or identify information that needs updating.

Thank you for reading, and happy learning!

---

<p align="center">
  <img src="Images/Overwhelmed%20Between%20Law%20and%20Code.png" alt="The challenges of learning Civil Procedure and Python programming" width="800">
</p>

<p align="center">
  <em>Whether you are learning Civil Procedure or Python, everyone starts somewhere. Learning something new takes time, patience, practice, and occasionally a sense of humor.</em>
</p>

<p align="center">
  <strong>When in doubt, the answer is either 42 or the Fourteenth Amendment.</strong>
</p>

<p align="center">
  <sub>AI-generated illustration created for this tutorial.</sub>
</p>

