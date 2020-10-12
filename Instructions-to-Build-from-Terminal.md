Building OpenRocket
-------------------

1. Install git
1. Install JDK 11 (OpenJDK 11 is probably the most popular).
1. Install Apache Ant and add to your PATH.
1. Clone the git repository from github
1. cd into the openrocket directory
1. Type `ant` to build the project

```
sudo apt-get install openjdk-11-jdk ant git 
mkdir -p ~/Code 
cd ~/Code 
git clone https://github.com/openrocket/openrocket 
cd openrocket
ant 
```
The JAR file is created as swing/build/jar/OpenRocket.jar

Running OpenRocket
------------------
To start the software from the JAR file run:
```
$ java -jar swing/build/jar/OpenRocket.jar
```
