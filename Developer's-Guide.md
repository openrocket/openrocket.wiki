This page contains information on the inner workings of OpenRocket and is meant primarily for developers interested in developing OpenRocket.

In addition to this page, information can be found in the [Technical documentation](https://github.com/openrocket/openrocket/releases/download/OpenRocket_technical_documentation-v13.05/OpenRocket_technical_documentation-v13.05.pdf) chapter 5.

## Obtaining the source code

OR is hosted on [GitHub](https://github.com/openrocket/openrocket/). You will need to clone the repository into your own workspace, using whatever git client is appropriate for your development environment (see below).

The [sourcespy dashboard](https://sourcespy.com/github/openrocketopenrocket/) provides a high level overview of architecture, build process and dependencies of the project. It describes Ant [tasks and dependencies](https://sourcespy.com/github/openrocketopenrocket/xx-otasks-.html), structure of [UI classes](https://sourcespy.com/github/openrocketopenrocket/xx-ouiswing-.html),  and other components of the system.

## Development Environments

### IntelliJ IDEA

At this writing (September 2023) most development is taking place using  [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/)

### Command Line and Editors

A second development environment is a combination of the command line and a text editor.

#### Obtaining the source code using the command line

To obtain the source code from the command line, type
<pre>
$ git clone git://github.com/openrocket/openrocket.git
</pre>

OR also uses dbcook's component database repo](https://github.com/dbcook/openrocket-database) as a submodule. To initialize the submodule in your local OR repo, run the following commands from your OR root directory:

<pre>
$ git submodule init
$ git submodule update
</pre>

**Note:** The source packages available on the OpenRocket web site (*.zip) are meant for building the application from source code, **NOT** for development purposes.  They do not contain all the project files etc.

#### Compilation

OR uses the <tt>ant</tt> build system.  The most import build targets are

<tt>$ ant</tt> _Compiles any necessary source files, and builds the jar file_  
<tt>$ ant clean</tt> _Deletes any artifacts of a previous compilation_  
<tt>$ ant unittest</tt> _Runs the unit test suite_

In addition, it is sometimes necessary to refresh OR's motor database from [thrustcurve](https://www.thrustcurve.org/) (this is only necessary when [thrustcurve](https://www.thrustcurve.org/) has been updated, or when debugging the thrust curve download code)  
<tt>$ ant serialize-motors</tt> _updates the motor database_

#### Execution
<pre>
$ java -jar swing/build/jar/OpenRocket.jar
</pre>

### Eclipse

At one time, [Eclipse](http://www.eclipse.org/) was the standard development environment for OR. While the following documentation is still provided for those who want to make use of it, in recent years our users have found setting up an Eclipse IDE for use with OR to be very challenging.

To obtain the source code from within Eclipse, you will need install the [EGit](http://www.eclipse.org/egit/) plugin to Eclipse.

## Running OpenRocket from Eclipse (tested with Eclipse Luna and OpenRocket v15.03, September, 2015) ##

The following steps should get you up and running with OpenRocket source code: <br/>

1) After downloading the source code, start Eclipse. <br/>
2) From the Eclipse main menu, select <b>File</b> -> <b>Import</b>. <br/> 
3) In the <i>Import</i> window that opens, select <b>General</b> -> <b>Existing Projects into Workspace</b>, then click <b>Next</b>. <br/>
4) In the <i>Select root directory</i> field, browse to the location of the OpenRocket source code that you downloaded. <br/>
5) In the file browser that appears, click on the <b>openrocket</b> root project directory. A list of projects should then appear in the <i>Projects</i> pane on the import window. <br/>
6) Select only these three projects from the list: <b>OpenRocket Core</b>, <b>OpenRocket Swing</b> and <b>OpenRocket Test Libraries</b>. (Note: As of v15.03 you no longer need to load the other projects to build OpenRocket on the desktop.) <br/>
7) Once those three projects have been selected, click <b>Finish</b>. Eclipse should start with those three projects shown in the <i>Package Explorer</i>. <br/>

<i>NOTE: You might see errors in some source files, reporting that various Java classes cannot be found. If that happens, you might try these steps to resolve these issues: </i> <br/>

8) In the <i>Project Explorer</i> pane in Eclipse, right-click on the project reporting the errors. Select <b>Properties</b>. <br/>
9) In the properties window that opens, select <b>Java Build Path</b> -> <b>Libraries</b>. <br/>
10) Make sure that the <i>JRE System Library</i> for your version of Java is seen in the list of libraries. <br/>
11) If it is NOT included in the list, click the <b>Add Library</b> button in the menu to the right. <br/>
12) From the <i>Add Library</i> window that appears, select <b>JRE System Library</b> from the list. Then click <b>Next</b>. <br/>
13) Make sure that the correct <i>Workspace</i> is selected in the next window that appears, and then click <b>Finish</b>. Once the <i>Add Library</i> window closes, you should then see the JRE System Library added to the list of libraries in the project properties window. <br/>
14) Click <b>OK</b>. Once the project properties window closes you will be returned to Eclipse, and hopefully the errors reported by the IDE will then resolve. <br/>
15) If there are still errors, you'll need to revert to Google for additional help. Googling the exact error string reported by Eclipse will most likely help you resolve any outstanding dependency issues. <br/>

<b>***</b> Also note that the main entry point for OpenRocket is in the <i>OpenRocket Swing</i> project, in the <b>net.sf.openrocket.startup.SwingStartup.java</b> file. With that file active OpenRocket should build and start. <br/>

Finally, remember that help is available either in the OpenRocket forums or in the main developers list. Good Luck! <br/> <br/>

## Marking TODO's

Often when writing code you know that something could be done better, but at the moment is either impossible or unreasonable.  These are commonly marked with a TODO comment.  The following convension is used to mark the importance of different TODO's:

* <code>// TODO: CRITICAL: Some comment</code> <br> A bug or something that is not yet implemented, and must be corrected before any release is made.  The Ant build script checks for these and prevents building if such a comment is found.
* <code>// TODO: HIGH: Some comment</code> <br> An important issue that should be looked into within this or the next major release.
* <code>// TODO: MEDIUM: Some comment</code> <br> Something that would make the software better, but does not represent a problem as such.
* <code>// TODO: LOW: Some comment</code> <br> Something that would be nice to do better in the future

## Debugging

### LogBack

OpenRocket uses [LogBack](http://logback.qos.ch/index.html) for logging.

If you want to change the default logging that OpenRocket uses, you can create or reuse a LogBack configuration file stored in openrocket/core/config. For example, you can use the logback-stdout-level-error.xml there which tells logback to log everything to stdout with logging level of Error (serious errors only).

To enable use of a LogBack configuration file, pass the JVM the following option during startup:

` -Dlogback.configurationFile=config/logback-stdout-level-error.xml `

See the [LogBack configuration page](http://logback.qos.ch/manual/configuration.html) for more details. 

### Log Levels

Log messages in openrocket are specified by one of six levels. You can specify which level of errors you want reported to standard out with a system property which you can add to your VM argument, e.g:
 
` -Dopenrocket.log.stdout=debug`

The error levels available are:

**ERROR** - Level for indicating a bug or error condition noticed in the software or JRE. No ERROR level events _should_ occur while running the program.
	
**WARN** - Level for indicating error conditions or atypical events that can occur during normal operation (errors while loading files, weird computation results etc).

**USER** - Level for logging user actions (adding and modifying components, running simulations etc).  A user action should be logged as soon as possible on this level.  The level is separate so that additional INFO messages won't purge user actions from a bounded log buffer.

**INFO** - Level for indicating general level actions the software is performing and other notable events during execution (dialogs shown, simulations run etc)
	
**DEBUG** - Level for indicating mid-results, outcomes of methods and other debugging information.  The data logged should be of value when analyzing error conditions and what has caused them.  Places that are called repeatedly during e.g. flight simulation should use the VBOSE level instead.

**VBOSE** - Level of verbose debug logging to be used in areas which are called repeatedly, such as computational methods used in simulations.  This level is separated to allow filtering out the verbose logs generated during simulations, DnD etc. from the normal debug logs.

In the code, the standard way to log errors is with 
 
` log.verbose("Error message");`

where log is defined in each class as :
 
` private static final LogHelper log = Application.getLogger();`

## Posting solutions for issues
Developing OpenRocket is a group effort, and with any group effort that doesn't want to end up in confusion, inefficiency and errors, you need management and some good ol' GitHub etiquette.

Whenever a user encounters a problem, he/she/they should post it as [an issue](https://github.com/openrocket/openrocket/issues). If you as a developer want to work on an issue, you should first communicate that you want to work on that issue. This can be done by commenting on the issue something like 'I would like to work on this issue'. This ensures that no more than one person works on a given issue. See, less confusion and more efficiency!

Before doing any programming, you need to prepare your git-environment on your computer. First you need to fork the official OpenRocket-repository to your account. If done correctly, you should see the forked OpenRocket-repository when you go to your GitHub-account. Now you have to clone your own OpenRocket-repository to your computer. Now you have your very own version of the OpenRocket-repo on your computer in which you can play around.

Next, you need to create a new branch of the repo that corresponds to the issue that you wish to solve. Give that branch a meaningful name, for example a branch for fixing issue #123 should be called 'issue-123'. Creating the branch could thus be made through command line (make sure that you're in the 'openrocket'-directory):
`git checkout -b issue-123`
This command automatically creates branch 'issue-123' and switches to that new branch.

Now you can unleash your wildest dreams onto the code.

_GitHub etiquette 1:_ make use of atomic commits. This means: don't fix 10 different issues and cram them in one commit. Split up commits into smaller commits that fix only one issue/feature. For example: I fixed an issue where a button would be displayed as red instead of blue, but I also found that there was a typo in a text somewhere else. Then put the button-fix in a separate commit, give it an appropriate name, and put the typo-fix in another commit. Atomic commits make it much easier for code reviewers to review the code changes.

_GitHub etiquette 2:_ good naming convention of a commit is in the form of '[#<issue-no>] <commit-info>'. Take the example of fixing the red button from issue #123: '[#123] Display red button as blue'. Mentioning '#123' will also automatically link your pull request to the corresponding issue.

Right, you've dug into the codebase, found that one nasty line that caused all your troubles and fixed it. It is now time to push your code and create a pull request of the branch from your own repository to the official repository. As your PR (Pull Request) text, it is good to have the following structure:
1. Explain briefly which issue that you are trying to solve, e.g. 'This PR solves #123 in which buttons were displayed as red instead of blue'
2. Next explain what the underlying issue was, e.g. 'The problem was that by default Java swing displays buttons as red.'
3. Next is how you fixed the issue, e.g. 'Fixed it by overriding the default button color to blue'
4. Finally, for other people to test your code, it is good to include a jar file of your fixed OpenRocket. This can be done using ant (more info [here](https://github.com/openrocket/openrocket/wiki/Instructions-to-Build-from-Terminal)). You can upload this jar-file to e.g. Dropbox or Google Drive and include it in your PR, e.g. 'Here is a jar file for testing: <link>' or if you're really GitHub-savvy, you can add a hyperlink to the 'jar file'-text.
If necessary, you can also include information on how to recreate the original issue so that testers can check whether your code solved the issue. If needed, you can also included information about the expected behavior so that others know what your solution should do.

An example PR is [#979](https://github.com/openrocket/openrocket/pull/979).

## Units used in OpenRocket

OpenRocket always uses internally pure SI units.  For example all rocket dimensions and flight distances are in meters, all masses are in kilograms, density is in kg/m³, temperature is in Kelvin etc.  This convention is also used when storing the design in the OpenRocket format.

The only exception to this rule is angles:
* Angles are represented as radians internally, but in the file format they are converted to degrees.  This is to make the file format more human-readable and to avoid rounding errors.
* Latitude and longitude of the launch site are represented in degrees both internally and externally.

When displaying measures to the user, the values are converted into the preferred units of the user.  This is performed using classes in the package <tt>net.sf.openrocket.unit</tt>.  The <tt>Unit</tt> class represents a single unit and it includes methods for converting between that unit and SI units in addition to creating a string representation with a suitable amount of decimals.  A <tt>UnitGroup</tt> describes a measurable quantity such as temperature and contains the units available for that quantity, such as Celcius, Fahrenheit and Kelvin.


## Rocket design loading and saving

_(This section is based on email correspondence)_


All file reading/writing is performed in the package
<tt>net.sf.openrocket.file</tt> and subpackages.  To implement a new
document loader it is necessary to extend the class <tt>RocketLoader</tt> and
implement the abstract method <tt>loadFromStream(InputStream)</tt>.  This
method simply loads the document and returns an <tt>OpenRocketDocument</tt>
object.

An <tt>OpenRocketDocument</tt> contains all the information about an opened
document, primarily the rocket structure and the simulations.  The
rocket structure is a simple tree-like structure of <tt>RocketComponents</tt>.
All of the components are in the package <tt>.rocketcomponent</tt>.  A diagram
of their hierarchy and a short explanation of each class is available
in my thesis section 5.1
[Documentation](http://openrocket.sourceforge.net/documentation.html)

I've implemented a simple XML reading framework (based on SAX), which
simplifies reading by assuming that XML elements can contain only
other elements or text content, but not both.  Both the OpenRocket and
Rocksim format abide with this restriction.

The framework is in the package <tt>.file.simplesax</tt>.  The primary class
that will be extended is <tt>ElementHandler</tt>, which contains three methods.
<tt>openElement()</tt> is called when a new subelement is found, and it
returns a new <tt>ElementHandler</tt> to handle that element (which can be the
object itself), or <tt>null</tt> in order to ignore that element and all of its
contents (for example for unknown elements). <tt>closeElement()</tt> is called
when the subelement ends, and <tt>endHandler()</tt> is called when the element
of the current handler ends.  The JavaDoc should provide the necessary
details.

There are a few ready handlers, the most useful of which will probably
be <tt>PlainTextHandler</tt>.  This handler accepts only text content and
ignores all subelements.  If the XML file contains
<nowiki><element>value</element></nowiki>, then the handler can return a
<tt>PlainTextHandler</tt> and handle the content within the <tt>closeElement()</tt>
method, removing the need to write a specialized handler for that
element.

The XML reading is initiated by calling <tt>SimpleSAX.readXML()</tt> with the
input source and the initial <tt>ElementHandler</tt>.

The OpenRocket document loading is implemented in
<tt>.file.openrocket.OpenRocketLoader</tt>.  Here I've used a bit more
boilerplate code to be able to define most of the rocket structure
preferences without needing separate handlers for them.


### The OpenRocket format (*.ork)

The OpenRocket native format uses the file extension *.ork.  It is an XML format, which can optionally be compressed using GZIP.  (The extension *.ork.gz is also accepted by the dialogs, though plain .ork is recommended.)

Currently the file format is not documented other than as the reference implementation, and no XML schema exists.  This will hopefully change in the future.  See [Units Used in OpenRocket](#units-used-in-openrocket) for details on units.

Every time the XML format changes, the file version number is increased.  This version number is not linked to the version of OpenRocket that created the file, but instead describes the file format.  Later versions of OpenRocket should attempt to store files in the oldest format that supports all the necessary features.  The changes in the format are described in the [fileformat.txt](https://github.com/openrocket/openrocket/blob/unstable/core/fileformat.txt) file in Git.

## Updating motor database
OR uses Thrustcurves.org for its thrustcurves/motors. Fetching this data is as of the writing of this documentation done manually using ant. To update the thrustcurves, simply run the following terminal command from the '[core](https://github.com/openrocket/openrocket/tree/unstable/core)' directory:

`ant serialize-motors`

This will fetch all the data and cache it inside '[core/resources/datafiles/thrustcurves/thrustcurves.ser](https://github.com/openrocket/openrocket/blob/unstable/core/resources/datafiles/thrustcurves/thrustcurves.ser)'. You can then simply make a pull request of the thrustcurves.ser-file to implement the changes into OR.

## Adding new libraries
Libraries are located in a dedicated lib directory in the Core and Swing module. To add a new library, just put the JAR of the library you want to include in the lib-folder of the module that you want to use the library in. E.g. if I have a JAR-file 'commonmark-0.18.1.jar' for the commonmark-java library that I would like to use in a Java class in the Core module, then put the JAR-file in /core/lib.

If you use IntelliJ as an IDE, you can also generate the JAR-file if you only have the Maven-code of your library. Just go to File > Project Structure, then under Modules select the module that you want the library to be in, hit the '+'-button, 'Library > From Maven', look up 'commonmark', select the right maven dependency in the dropdown menu and then check 'Download to' and as file path direct to your local core/lib or swing/lib folder.

Now you still need to link the JAR library to the project. Add the classpathentry in the core/.classpath or swing/.classpath. E.g. for the commonmark library in the core module, add this line to core/.classpath: <classpathentry kind="lib" path="lib/commonmark-0.18.1.jar"/>. Also add this dependency to swing/.classpath with <classpathentry kind="lib" path="/OpenRocket Core/lib/commonmark-0.18.1.jar"/>.

If you use IntelliJ and did not add the library using the Project Structure as mentioned above, also include the necessary info in 'core/OpenRocket Core.iml'.

Finally, we still need to update swing/build.xml to include the library for when we build the project into a JAR. For the commonmark-library, include the line <zipfileset src="${core.dir}/lib/commonmark-0.18.1.jar"/>.

_Note: using externalized lib-folders with JAR-file libraries is an archaic way of library management. If you would like to help in porting OR's libraries to Maven or Gradle, be my guest!_