# MinGW version
The version of MinGW provided with CLion works for everything except for the threading library.  The version of MinGW currently in use is version x64-4.81, rev5.
A link to the source forge portal is [here](http://sourceforge.net/projects/mingwbuilds/files/host-windows/releases/4.8.1/64-bit/threads-posix/sjlj/).  The particular file generally used is [here](http://sourceforge.net/projects/mingwbuilds/files/host-windows/releases/4.8.1/64-bit/threads-posix/sjlj/x64-4.8.1-release-posix-sjlj-rev5.7z/download).
Once downloaded, simply replace the existing MinGW folder in C:\ with the one contained inside of the 7z package.  This way no modifications to CLion need to be made to make it reference the new version of MinGW.

After all of this is done, the project should compile, but it still won't run until some .dlls are added to the bin directory of draco.  These three fioles can be found in the MinGW bin directory, which is typically C:\MinGW\bin\.