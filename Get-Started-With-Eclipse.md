1. Navigate in the repo hierachy to /client/eclipse/ and delete the .metadata folder if there is one.
2. Open eclipse, start a new workspace, and browse to /client/eclipse
3. In eclipse, do Import/General/Existing Projects into Workspace
4. In eclipse, browse to the same /client/eclipse/ directory and click ok

This should present you with a menu of 10 or so projects. Make sure all are selected. and click Ok.

This should result in a lot of compilation activity, and end with a few warnings and no errors.

In eclipse, in the debug menu, select "Debug Configurations" "Java Application" "Boardspace Offline Viewer for Hex"
and click on Debug.  This should launch the debug/development GUI for Hex.
