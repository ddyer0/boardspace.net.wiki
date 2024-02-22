This sets up the standard Eclipse projects that are used to develop and build Boardspace, both for Desktop java
and for mobiles. 
1. Navigate in the repo hierachy to /client/eclipse/ and delete the .metadata folder if there is one.
2. Open eclipse, start a new workspace, and browse to /client/eclipse
3. In eclipse, do Import/General/Existing Projects into Workspace
4. In eclipse, browse to the same /client/eclipse/ directory and click ok

This should present you with a menu of 10 or so projects. Make sure all are selected. and click Ok.
Some of the projects may contain physical paths that need to be changed to match where you placed
your repository.  Editing the build paths of the affected projects should resolve all the errors.

This should result in a lot of compilation activity, and end with a few warnings and no errors.

In eclipse, in the debug menu, select "Debug Configurations" "Java Application" "Boardspace Offline Viewer for Hex"
and click on Debug.  This should launch the debug/development GUI for Hex.

The projects are these:

* boardspace this is the master directory for all the games.  New games should be added here, or in a separate project
* boardspace-cn1-prod this is the production project for mobiles.  The outputs are ready to submit to the app stores.
* boardspace-cn2 these are the development and testing project for mobiles.  Outputs are normally installed on test devices without going through the app stores.  These use the same sources as the production projects.
* boardspace core these are the core files, shared by all games.  If you're developing a new game, you shouldn't need to modify them.
* boardspace strings this is the master management for translatable strings.  Its only important when deploying a new game.
* jzlib this is a patch for the standard zip file reader.  The classes it supercedes had some problems with unicode file names.
* bsh a cute debugging aid I don't use much.  Really it's optional.
* joi associated with bsh
* pf another cute (and optional) debugging aid.

Note that the desktop development environment is not used directly to build the deployed .jar files. In principle there
could be an "ant" or "maven" build process, but there is not.  Instead see [Deploying to Desktop](https://github.com/ddyer0/boardspace.net/wiki/Deploying-to-Desktop)

One other important note.  The mobile branch uses a toolkit and service called https://codenameone.com/ which requires
a paid subscription to build the apps.  The sources for the mobile are *almost* a copy of the sources for the desktop
java version.  Most files differ only in some #include files in the headers.  In general, unless debugging features that
are specific to mobiles, do all development and debugging using the desktop sources, then copy the results to the mobile
branch.  

## Maven Builds
An additional complication of the mobile/codename1 branch of development is that the main builds (described above) are using
semi-legacy methods.  The modern and preferred method to develop mobiles uses Maven instead of Ant to build things. The client/maven/
folder has a set of working codename1 builds using this newer tech.  It shares all the java sources with the "ant" codename1
builds.   If you need to use the maven builds, one *very important* requirement is that you must use a legacy JDK to build 
with them.  Currently recommended is jdk-1.18.   In Eclipse, preferences, java add and select as default a jdk1-1.8 environment.



