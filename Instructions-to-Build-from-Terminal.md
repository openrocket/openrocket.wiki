Building OpenRocket
-------------------

1. Install git
1. Install JDK 17 (OpenJDK 17 is probably the most popular).
1. Install Apache Ant and add to your PATH.
1. Clone the git repository from github
1. cd into the openrocket directory
1. Initialize the component database submodule
1. Type `ant` to build the project

```
sudo apt-get install openjdk-17-jdk ant git 
mkdir -p ~/Code 
cd ~/Code 
git clone https://github.com/openrocket/openrocket 
cd openrocket
git submodule init
git submodule update
ant 
```

As for Windows (using the [scoop](https://scoop.sh/) package manager):
```
scoop bucket add java
scoop install openjdk17 ant git
mkdir -p ~/Code 
cd ~/Code 
git clone https://github.com/openrocket/openrocket 
cd openrocket
git submodule init
git submodule update
ant 
```
Used on Windows 10, not thoroughly tested but gets the app running.

The JAR file is created as swing/build/jar/OpenRocket.jar

Running OpenRocket
------------------
To start the software from the JAR file run:
```
$ java -jar swing/build/jar/OpenRocket.jar
```
