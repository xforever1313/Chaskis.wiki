These are instructions on how to set up your environment for development:

# Windows

# Linux

## Arch
* *nuget* - For getting packages Chaskis uses
* *git* - Getting the source code
* *mono* - For running and compiling source code with xbuild (xbuild appears to be included with mono).

To create a package, you must install the following:
* **pacman** - for makepkg... although pacman should be included with your install.  If not, how is Arch working 0_0.

## Fedora

You need to install the following packages:
* **nuget** - For getting packages Chaskis uses
* **git** - Getting the source code
* **mono-devl** - For compiling the source code with xbuild.

To create the RPM package, you must install the following:
* **rpmlint** - Ensure there are no typos or syntax errors in the spec file
* **fedora-packager** - To build an RPM package.
* _source:_ [https://fedoraproject.org/wiki/How_to_create_an_RPM_package](https://fedoraproject.org/wiki/How_to_create_an_RPM_package)
