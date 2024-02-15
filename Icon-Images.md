
The standard size for "icon" images is 120x120 pixels.   Each new game needs at few, and
unfortunately they have to be copied and deployed in a number of different places.  Usually
the icons are some representation of the game board or a zoomed up portion.  Here's the
current set for Hive

![icon 1](https://github.com/ddyer0/boardspace.net/blob/main/server/boardspace.net/html/images/samples/hive/sample1.jpg)
![icon 2](https://github.com/ddyer0/boardspace.net/blob/main/server/boardspace.net/html/images/samples/hive/sample2.jpg)
![icon 3](https://github.com/ddyer0/boardspace.net/blob/main/server/boardspace.net/html/images/samples/hive/sample3.jpg)

* Two or three images of this type are stored in /images/samples/{gamename}/, and a random one is used to create the
home page https://boardspace.net/

* Another copy with two images is deployed in /[client](https://github.com/ddyer0/boardspace.net/tree/main/client)/[boardspace-java](https://github.com/ddyer0/boardspace.net/tree/main/client/boardspace-java)/[boardspace-games/icons/](https://github.com/ddyer0/boardspace.net/tree/main/client/boardspace-java/boardspace-games/icons/). These icons must have the name <gamename>-sample1 and <gamename>-sample2.  They're used in the offline game launcher.
The codename1 branch should contain these images in the icons.res file, which is deployed in the /java/appdata/ folder, whose contents
are downloaded and cached, rather than installed in the app's .apk or .ipa file.

* A third copy should be deployed with the per-game images, loaded by the game, and set as the game icon, which appears on various
system windows when the game is active.   The codename1 branch should contain this image in the per-game .res file
