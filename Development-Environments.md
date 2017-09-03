These are instructions on how to set up your environment for development:

# Windows

# Linux

## Arch
* *nuget* - For getting packages Chaskis dependencies
* *git* - Getting the source code
* *mono* - For running and compiling source code with xbuild (xbuild appears to be included with mono).

To create a package, you must install the following:
* **pacman** - for makepkg... although pacman should be included with your install.  If not, how is Arch working 0_0.

## Fedora

You need to install the following packages:
* **nuget** - For getting packages Chaskis dependencies
* **git** - Getting the source code
* **mono-devl** - For compiling the source code with xbuild.

You may need to sync your certs if Nuget fails due to ```routines:OPENSSL_internal:CERTIFICATE_VERIFY_FAILED```
* ```sudo cert-sync /etc/pki/tls/certs/ca-bundle.crt```
* _Source_: [https://www.pokorra.de/2017/04/mono-problems-with-certificates-for-using-nuget/](https://www.pokorra.de/2017/04/mono-problems-with-certificates-for-using-nuget/)

To create the RPM package, you must do the following:
* Install **rpmlint** - Ensure there are no typos or syntax errors in the spec file
* Install **fedora-packager** - To build an RPM package.
* Add yourself to the mock group ```usermod -a -G mock yourusername```
* _source:_ [https://fedoraproject.org/wiki/How_to_create_an_RPM_package](https://fedoraproject.org/wiki/How_to_create_an_RPM_package)
