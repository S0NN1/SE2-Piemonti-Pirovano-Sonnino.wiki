Follow compiling installation steps without **Maven** section.
# Requirements
- **Java SE JDK 15** ([OracleJDK](https://jdk.java.net/15/), [OpenJDK](https://openjdk.java.net/projects/jdk/15/))
## Backend
### Windows self contained installer
 - Download the executable file from [**Release page**](https://github.com/PiroX4256/SE2-Piemonti-Pirovano-Sonnino/releases) on our Github repo.
 - Install it following the wizard installation tool.
 - Navigate to the installation directory (usually `C:\Program Files\clupServer`).
 - Edit the `application.yaml` file under **app** folder:

**Spring.datasource**

- **url**: replace <url> with your database domain address and <db_name> with the database's name.
- **username**: your database's administrator username.
- **password**: your database's administrator password.

**Spring.mail**

- **host**: your SMTP server hostname.
- **username**: your SMTP sender username.
- **password**: your SMTP sender password.

**Server.port**

- **port**: application server port.
- Save and exit.
- Launch clupServer shortcut from your Desktop.

### Cross-platform JAR Package
- Download the zip archive from [**Release page**](https://github.com/PiroX4256/SE2-Piemonti-Pirovano-Sonnino/releases) page on our Github repo.
- Extract the two files in the same folder.
- Edit the `application.yaml` as stated in the Windows self-contained installer section.
- Launch it from your terminal with the following command:

```bash
java -jar clup<version>.jar spring.config.location=application.yaml
```

## Mobile Application

### Store Builds

Download the application based on your platform following the provided links:

<a href="https://testflight.apple.com/join/LPYEOhGr">
<div padding="35px" display="inline-block">
<img src="https://github.com/S0NN1/SE2-Piemonti-Pirovano-Sonnino/blob/main/IT/docs/latex/assets/apple.png" width="300" >
</div>
<a href="https://play.google.com/store/apps/details?id=it.polimi.c_lup">
<img src="https://raw.githubusercontent.com/S0NN1/SE2-Piemonti-Pirovano-Sonnino/main/IT/docs/latex/assets/google.png" display="inline-block" width="300">


### Github Builds (Android only)
Download the application by accessing the [**Release page**](https://github.com/PiroX4256/SE2-Piemonti-Pirovano-Sonnino/releases) page on our Github repo or by clicking the link here.