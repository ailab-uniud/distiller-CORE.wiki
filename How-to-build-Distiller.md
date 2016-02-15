# Building Distiller

To build Distiller, you will need Java 8 and Maven.

Here we provide the instruction for building Distiller from source using the command line. You can also build Distiller using you favourite IDE. You can easily find the instructions for [Netbeans](https://netbeans.org/kb/docs/ide/git.html), [Eclipse](https://wiki.eclipse.org/EGit/User_Guide), [IntelliJ](https://www.jetbrains.com/idea/help/using-git-integration.html). Please remember that Distiller uses Maven to manage dependencies, so you will have to set up your IDE accordingly.

## Linux

We give the steps to install Distiller for Linux Ubuntu. If you use another Debian-based distribution, the instructions above should run seamlessly. 

### 1. Downloading the code

We advise you to download the source code using `git`. This way, it will be easier for you to keep your local copy of the software updated.

To install `git`,  run the following command:
```bash
$ sudo apt-get install git
```

If you don't want toO install git, you can just download the latest source code using `wget`:

```bash
$ wget https://github.com/ailab-uniud/distiller-CORE/archive/master.zip
$ unzip master.zip -d distiller-CORE
```

### 2. Installing Java 8

To compile Distiller, you will need Java 8 SDK. To install Java 8 SDK, please run the following commands:

```bash
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
```

### 3. Installing Maven

To compile Distiller, you will need the Mavan software, which is used by our software to manage dependencies. To install the Maven, please run the following commands:

```bash
$ sudo apt-get install maven
```

### Final step: Download and build Distiller

To download and build Distiller, after you completed the previous steps, just run:

```bash
$ git clone https://github.com/ailab-uniud/distiller-CORE.git
$ cd distiller-CORE
$ mvn compile
$ mvn package
```
You will find the packaged jar with all the dependencies in the `target` folder.