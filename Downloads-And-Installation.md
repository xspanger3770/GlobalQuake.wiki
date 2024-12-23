<h1>Downloading and Installation Guide</h1>
<h2>Table of Contents</h2>

Java Download | Java Installation | Environment Variables | GlobalQuake
-- | -- | -- | --
Windows | Windows | Windows | Download
Linux | Linux | Linux | Installation
MacOS | MacOS | MacOS | Running


<hr>
<h2>Java</h2>
<p><strong>Note</strong>: If Java is already installed, skip to the <a href="#globalquake">GlobalQuake</a> section.</p>
<blockquote>
<p><strong>Important</strong>: Java is available for two architectures: <code>x86-64</code> (commonly referred to as <code>x64</code>) and <code>arm64</code>. Most systems use <code>x86-64</code>. If you encounter errors, ensure you’ve downloaded the version that matches your system's architecture. Recent MacOS devices may use <code>arm64</code>.</p>
</blockquote>
<h3>Download</h3>
<p>
Download Java 17 from the official Oracle site:</p>
<ul>
<li><a href="https://www.oracle.com/java/technologies/downloads/#jdk17-windows">Windows</a></li>
<li><a href="https://www.oracle.com/java/technologies/downloads/#jdk17-linux">Linux</a></li>
<li><a href="https://www.oracle.com/java/technologies/downloads/#jdk17-mac">MacOS</a></li>
</ul>
<h4>Windows</h4>
<p>
Download the <strong>x64 Installer</strong> or <strong>x64 MSI Installer</strong>.</p>
<h4>Linux</h4>
<p>
Choose a package based on your Linux distribution:</p>
<ul>
<li><strong>Debian-based (e.g., Ubuntu)</strong>: Download the <strong>x64 Debian Package</strong>.</li>
<li><strong>RedHat-based (e.g., Fedora)</strong>: Download the <strong>x64 RPM Package</strong>.</li>
</ul>
<h4>MacOS</h4>
<p>
Download the <strong>x64 DMG Installer</strong>.</p>
<hr>
<h3>Installation</h3>
<p></p>
<h4>Windows</h4>
<p></p>
<ol>
<li>Download the installer.</li>
<li>Open the installer and follow the prompts:
<ul>
<li>Click <strong>Next</strong>.</li>
<li>(Optional) Choose a custom installation directory by creating a folder and selecting it.</li>
<li>Click <strong>Install</strong>, and then <strong>Close</strong> once the installation completes.</li>
</ul>
</li>
<li>If you used a custom installation path, set up <a href="#setting-environment-variables">Environment Variables</a>.</li>
</ol>
<h4>Linux</h4>
<p></p>
<p><strong>For Debian-based distributions (e.g., Ubuntu)</strong>:</p>
<ol>
<li>Open the downloaded <strong>.deb</strong> file with your package manager.</li>
<li>Click <strong>Install</strong> and authenticate if prompted.</li>
<li>Verify installation in the terminal:
<pre><code class="language-bash">java -version
</code></pre>
If it shows a version number, the installation was successful. If not, retry.</li>
</ol>
<p><strong>For RedHat-based distributions (e.g., Fedora)</strong>:</p>
<ol>
<li>Open the terminal.</li>
<li>Run:
<pre><code class="language-bash">sudo rpm -i https://download.oracle.com/java/17/latest/jdk-17_linux-x64_bin.rpm
</code></pre>
</li>
<li>Verify installation:
<pre><code class="language-bash">java -version
</code></pre>
</li>
</ol>
<h4>MacOS</h4>
<p>
Under construction.</p>
<hr>
<h3>Setting Environment Variables</h3>
<p></p>
<p>To enable Java apps, you must set up the <strong>Path</strong> environment variable.</p>
<h4>Windows</h4>
<p></p>
<ol>
<li>Search for <strong>Environment Variables</strong> in the start menu and select <strong>Edit the system environment variables</strong>.</li>
<li>Click <strong>Environment Variables</strong>.</li>
<li>Under <strong>System Variables</strong>, find and edit the <strong>Path</strong> variable.</li>
<li>Add the folder path where Java is installed.</li>
<li>Confirm changes by clicking <strong>OK</strong> on all windows.</li>
</ol>
<h4>Linux</h4>
<p>
Under construction.</p>
<h4>MacOS</h4>
<p>
Under construction.</p>
<hr>
<h2>GlobalQuake</h2>
<p></p>
<h3>Download</h3>
<p></p>
<ol>
<li>Visit the <a href="https://github.com/xspanger3770/GlobalQuake/releases">GlobalQuake releases page</a>.</li>
<li>Download the latest <code>GlobalQuake_x.x.x.jar</code> file.</li>
<li>If your browser warns that the file may be harmful, confirm the download.</li>
</ol>
<h3>Installation</h3>
<p></p>
<ol>
<li>Move the <code>.jar</code> file to your preferred directory.</li>
<li>Organize by creating a dedicated folder, as the app generates additional files.</li>
</ol>
<h3>Running</h3>
<p></p>
<h4>Windows</h4>
<ul>
<li>Double-click the <code>.jar</code> file to run it.</li>
</ul>
<h4>Linux</h4>
<ul>
<li>Open a terminal, navigate to the folder containing the <code>.jar</code>, and run:
<pre><code class="language-bash">java -jar GlobalQuake_x.x.x.jar
</code></pre>
</li>
</ul>
<h4>Additional Parameters</h4>
<p>Add memory and performance parameters when launching:</p>
<pre><code class="language-bash">java -jar -Xms4G -Xmx4G -Dsun.java2d.opengl=true GlobalQuake_x.x.x.jar
</code></pre>
<blockquote>
<p><strong>Tip</strong>: Adjust memory (<code>-Xms</code> and <code>-Xmx</code>) as per your system's RAM, ensuring enough remains for the OS.</p>
</blockquote>
<hr>
<p>This streamlined version improves readability while preserving all necessary details. Let me know if you'd like further adjustments!</p></body></html><!--EndFragment-->
</body>
</html>Here's a rewritten version of your wiki:

---

# Downloading and Installation Guide

## Table of Contents

| [[Java Download](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-download)](#java-download) | [[Java Installation](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-installation)](#java-installation) | [[Environment Variables](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#setting-environment-variables)](#setting-environment-variables) | [[GlobalQuake](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#globalquake)](#globalquake) |
|---------------------------------|-----------------------------------------|--------------------------------------------------------|-----------------------------|
| [[Windows](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-download-windows)](#java-download-windows) | [[Windows](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-installation-windows)](#java-installation-windows)    | [[Windows](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#environment-variables-windows)](#environment-variables-windows)              | [[Download](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#globalquake-download)](#globalquake-download) |
| [[Linux](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-download-linux)](#java-download-linux)   | [[Linux](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-installation-linux)](#java-installation-linux)        | [[Linux](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#environment-variables-linux)](#environment-variables-linux)                  | [[Installation](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#globalquake-installation)](#globalquake-installation) |
| [[MacOS](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-download-macos)](#java-download-macos)   | [[MacOS](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#java-installation-macos)](#java-installation-macos)        | [[MacOS](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#environment-variables-macos)](#environment-variables-macos)                  | [[Running](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#globalquake-running)](#globalquake-running) |

---

## Java

**Note**: If Java is already installed, skip to the [[GlobalQuake](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#globalquake)](#globalquake) section.

> **Important**: Java is available for two architectures: `x86-64` (commonly referred to as `x64`) and `arm64`. Most systems use `x86-64`. If you encounter errors, ensure you’ve downloaded the version that matches your system's architecture. Recent MacOS devices may use `arm64`.

### Download
<a name="java-download"></a>
Download Java 17 from the official Oracle site:
- [[Windows](https://www.oracle.com/java/technologies/downloads/#jdk17-windows)](https://www.oracle.com/java/technologies/downloads/#jdk17-windows)
- [[Linux](https://www.oracle.com/java/technologies/downloads/#jdk17-linux)](https://www.oracle.com/java/technologies/downloads/#jdk17-linux)
- [[MacOS](https://www.oracle.com/java/technologies/downloads/#jdk17-mac)](https://www.oracle.com/java/technologies/downloads/#jdk17-mac)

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
3. If you used a custom installation path, set up [[Environment Variables](https://github.com/xspanger3770/GlobalQuake/wiki/Downloads-And-Installation/_edit#setting-environment-variables)](#setting-environment-variables).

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
1. Visit the [[GlobalQuake releases page](https://github.com/xspanger3770/GlobalQuake/releases)](https://github.com/xspanger3770/GlobalQuake/releases).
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