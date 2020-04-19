Building OpenRocket
-------------------

1. Install JDK 11 (OpenJDK 11 is probably the most popular).
2. Install Apache Ant and add to your PATH.
3. Git clone the code as you have done.
4. cd into openrocket folder
5. Type `ant` to build the project.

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
$ java -jar OpenRocket.jar
```
