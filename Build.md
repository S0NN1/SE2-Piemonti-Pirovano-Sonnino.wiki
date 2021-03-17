
# Requirements
- **Java SE JDK 15** ([OracleJDK](https://jdk.java.net/15/), [OpenJDK](https://openjdk.java.net/projects/jdk/15/))
- [**Maven**](https://maven.apache.org/) **framework version 3.0 (or newer)**

# Windows

If you use [**Windows Subsystem for Linux (WSL)**](https://docs.microsoft.com/en-us/windows/wsl/install-win10) or [**MinGW**](http://mingw-w64.org/doku.php) you can skip to Linux installation [steps](https://github.com/S0NN1/SE2-Piemonti-Pirovano-Sonnino/wiki/Installation).

## Installing Java

Download [**OracleJDK**](https://jdk.java.net/15/) or [**OpenJDK**](https://openjdk.java.net/projects/jdk/15/).
Extract content from the zip folder to your preferred location, then go to `Start>Edit the system environment variables>Environment Variables`.

In the `User` Section select `Path` variable and click on `Edit`; select `New` and type `C:\Users\<your-user>\<path-to-extracted-folder>\bin`, then save and exit.

Open `Start>cmd.exe` and verify your Java version by typing the following command:

```bash
java -version
```

## Installing Maven

Download [**Maven**](https://maven.apache.org/).

Extract to the preferred location and repeat the above steps.

Verify your Maven version by typing the following command:

```bash
mvn --version
```

# Linux

If you want to download Maven and JavaJDK with your package manager be sure to fulfill the system requirements otherwise follow the next steps.

## Installing Java

Download JavaJDK based on your distro or OpenJDK 15 here.

### Linux Platforms

Navigate to your preferred install location and extract the .tar.gz archive file using:

```bash
tar zxvf jdk-15.<version-number>-x64_bin.tar.gz
```
Now let's set the PATH variable by typing the following code:

```bash
cd $HOME
nano .bashrc
```

Add the following line to the end of `.bashrc`:

```bash
export PATH=/<path-to-extracted-folder>/bin:$PATH
```

Verify your Java version by typing the following command:

```bash
java -version
```
### Debian-Based Linux Platforms

Type:

```bash
sudo apt install /path/to/package/name.deb
```

Verify your Java version by typing the following command:

```bash
java -version
```

### RPM-Based Linux Platforms

Type the following command to install the package:

```bash
rpm -ivh jdk-15.<version-number>-x64_bin.rpm
```

Upgrade the package using the following command:

```bash
rpm -Uvh jdk-15.<version-number>-x64_bin.rpm
```

You can now delete the `.rpm` file and verify your installation by typing:

```bash
java -version
```

## Installing Maven

Download [**Maven**](https://maven.apache.org/), extract it with:

```bash
tar zxvf maven.<version-number>-x64_bin.tar.gz
```

Set `PATH` variable by appending this command to `.bashrc` as previous steps:

```bash
cd $HOME
nano .bashrc
export PATH=/<path-to-extracted-folder/bin:$PATH
```
# MacOS

## Installing Java
Download [**JavaJDK 15**](https://www.oracle.com/java/technologies/javase/jdk15-archive-downloads.html), double-click on .dmg file and **Install** it.

Verify your Java version by typing the following command:

```bash
java -version
```

## Installing Maven
Follow Linux installation steps.

# Compiling the source files

- Open the terminal and navigate to the root application folder (containing pom.xml).
- Type `mvn package -Dmaven.test.skip=true` and hit **Enter**.

### Why am I skipping maven test phase?

Because since there is no data source connected, it cannot perform tests on it.
If you want to include the test phase, you will need to edit `the application.yaml` file located under `src/main/resources` as specified in the Installation section.
