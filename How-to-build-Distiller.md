# Building Distiller

To build Distiller, you will need Java 8 and Maven. We also _strongly_ recommend that you use `git` to download the latest revision of the software.

Here we provide the instructions for building Distiller from source using the command line, but you can also build Distiller using your favourite IDE. You can easily find the instructions for how to manage `git` repositories in [Netbeans](https://netbeans.org/kb/docs/ide/git.html), [Eclipse](https://wiki.eclipse.org/EGit/User_Guide), [IntelliJ](https://www.jetbrains.com/idea/help/using-git-integration.html), or your IDE of choice. Please remember that Distiller uses Maven to manage dependencies, so you will have to set up your IDE accordingly.

## Linux

We give the steps to download and build Distiller for Linux Ubuntu. If you use another Debian-based distribution, the instructions above should run seamlessly. 

### 1. Downloading the code

We advise you to download the source code using `git`. This way, it will be easier for you to keep your local copy of the software updated.

To install `git`,  open a terminal and run the following command:
```bash
$ sudo apt-get install git
```

### 2. Installing Java 8

To compile Distiller, you will need Java 8 SDK. Unfortunately, Java is not included in the default Ubuntu repositories, so you'll have to add the unofficial PPAs from [webupd8](http://www.webupd8.org/) to your repository list. To add the PPA and install Java 8 SDK, please run the following commands:

```bash
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
```

### 3. Installing Maven

To compile Distiller, you will need the Mavan software, which is used by our software to manage dependencies. To install Maven, please run the following command:

```bash
$ sudo apt-get install maven
```

### 4. Download and build Distiller

To download and build Distiller, after you completed the previous steps, just run:

```bash
$ git clone https://github.com/ailab-uniud/distiller-CORE.git
$ cd distiller-CORE
$ mvn compile
$ mvn package
```
You will find the packaged jar with all the dependencies in the `target` folder.

If you, for any reason, don't want to/can't install `git`, you can download the latest source code using the `wget` utility:

```bash
$ wget https://github.com/ailab-uniud/distiller-CORE/archive/master.zip
$ unzip master.zip -d distiller-CORE
```

### 5. Additional dependencies: R

For some advanced features, Distiller needs the [R software for statistical computing](http://www.r-project.org). To install R, you just have to type:
```bash
$ sudo apt-get install R
```
Now you're ready to use Distiller.
