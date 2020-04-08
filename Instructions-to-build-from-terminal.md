@Houkime writes:

#340 points to the [Developer's Guid](http://wiki.openrocket.info/Developer%27s_Guide) as a source for building instructions, but it is needlessly convoluted and tied to IDE (which i don't use).

On the other side, build.xml is just an Apache Ant build file.
Actual build_from_terminal instructions are extremely simple:

Building from source
Unix-like systems (Linux / BSD / MacOS /...)
Install Apache Ant (e.g. sudo pacman -S ant for Arch Linux)
Clone and build:
```
git clone https://github.com/openrocket/openrocket
cd openrocket
ant
```
Run the .jar with `java -jar swing/build/jar/OpenRocket.jar` or copy it wherever you need
I am not sure about my exact wording and whether to include git and JDK itself in the required packages, but even like that it will have some value if added to README.md i think.
Works on my Arch Linux (while downloaded .jar doesn't btw).

About Windows I cannot provide instructions though since i don't have it.

Your instructions are in essence correct. This is the basic procedure, assuming Linux, as you mentioned:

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
cd openrocket/core 
ant 
```