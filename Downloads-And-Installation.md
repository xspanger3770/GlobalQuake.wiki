# Downloading and Installation Guide

## Table of Contents

| [Java Download](#java-download) | [Java Installation](#java-installation) | [Environment Variables](#setting-environment-variables) | [GlobalQuake](#globalquake) |
|---------------------------------|-----------------------------------------|--------------------------------------------------------|-----------------------------|
| [Windows](#java-download-windows) | [Windows](#java-installation-windows)    | [Windows](#environment-variables-windows)              | [Download](#globalquake-download) |
| [Linux](#java-download-linux)   | [Linux](#java-installation-linux)        | [Linux](#environment-variables-linux)                  | [Installation](#globalquake-installation) |
| [MacOS](#java-download-macos)   | [MacOS](#java-installation-macos)        | [MacOS](#environment-variables-macos)                  | [Running](#globalquake-running) |

---

## Java

**Note**: If Java is already installed, skip to the [GlobalQuake](#globalquake) section.

> **Important**: Java is available for two architectures: `x86-64` (commonly referred to as `x64`) and `arm64`. Most systems use `x86-64`. If you encounter errors, ensure you’ve downloaded the version that matches your system's architecture. Recent MacOS devices may use `arm64`.

### Download
<a name="java-download"></a>
Download Java 17 from the official Oracle site:
- [Windows](https://www.oracle.com/java/technologies/downloads/#jdk17-windows)
- [Linux](https://www.oracle.com/java/technologies/downloads/#jdk17-linux)
- [MacOS](https://www.oracle.com/java/technologies/downloads/#jdk17-mac)

#### Windows
<a name="java-download-windows"></a>
Download the **x64 Installer** or **x64 MSI Installer**.

#### Linux
<a name="java-download-linux"></a>
Choose a package based on your Linux distribution:
- **Debian-based (e.g., Ubuntu)**: Download the **x64 Debian Package**.
- **RedHat-based (e.g., Fedora)**: Download the **x64 RPM Package**.

#### MacOS
<a name="java-download-macos"></a>
Download the **x64 DMG Installer**.

---

### Installation
<a name="java-installation"></a>

#### Windows
<a name="java-installation-windows"></a>
1. Download the installer.
2. Open the installer and follow the prompts:
   - Click **Next**.
   - (Optional) Choose a custom installation directory by creating a folder and selecting it.
   - Click **Install**, and then **Close** once the installation completes.
3. If you used a custom installation path, set up [Environment Variables](#setting-environment-variables).

#### Linux
<a name="java-installation-linux"></a>

**For Debian-based distributions (e.g., Ubuntu)**:
1. Open the downloaded **.deb** file with your package manager.
2. Click **Install** and authenticate if prompted.
3. Verify installation in the terminal:
   ```bash
   java -version
   ```
   If it shows a version number, the installation was successful. If not, retry.

**For RedHat-based distributions (e.g., Fedora)**:
1. Open the terminal.
2. Run:
   ```bash
   sudo rpm -i https://download.oracle.com/java/17/latest/jdk-17_linux-x64_bin.rpm
   ```
3. Verify installation:
   ```bash
   java -version
   ```

#### MacOS
<a name="java-installation-macos"></a>
Under construction.

---

### Setting Environment Variables
<a name="setting-environment-variables"></a>

To enable Java apps, you must set up the **Path** environment variable.

#### Windows
<a name="environment-variables-windows"></a>
1. Search for **Environment Variables** in the start menu and select **Edit the system environment variables**.
2. Click **Environment Variables**.
3. Under **System Variables**, find and edit the **Path** variable.
4. Add the folder path where Java is installed.
5. Confirm changes by clicking **OK** on all windows.

#### Linux
<a name="environment-variables-linux"></a>
Under construction.

#### MacOS
<a name="environment-variables-macos"></a>
Under construction.

---

## GlobalQuake
<a name="globalquake"></a>

### Download
<a name="globalquake-download"></a>
1. Visit the [GlobalQuake releases page](https://github.com/xspanger3770/GlobalQuake/releases).
2. Download the latest `GlobalQuake_x.x.x.jar` file.
3. If your browser warns that the file may be harmful, confirm the download.

### Installation
<a name="globalquake-installation"></a>
1. Move the `.jar` file to your preferred directory.
2. Organize by creating a dedicated folder, as the app generates additional files.

### Running
<a name="globalquake-running"></a>

#### Windows
- Double-click the `.jar` file to run it.

#### Linux
- Open a terminal, navigate to the folder containing the `.jar`, and run:
  ```bash
  java -jar GlobalQuake_x.x.x.jar
  ```

#### Additional Parameters
Add memory and performance parameters when launching:
```bash
java -jar -Xms4G -Xmx4G -Dsun.java2d.opengl=true GlobalQuake_x.x.x.jar
```
> **Tip**: Adjust memory (`-Xms` and `-Xmx`) as per your system's RAM, ensuring enough remains for the OS.