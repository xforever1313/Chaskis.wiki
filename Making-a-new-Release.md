These are the steps for making a new release.

  * Update ChaskisCore version if needed (currently located in Chaskis/ChaskisCore/Chaskis.Core.csproj in the Version tag).
  * Update Chaskis version (ALWAYS need to do this.  Located in Chaskis/Chaskis/Chaskis.cs under VersionStr).

## On Windows:
  * Update ALL touched plugins since the previous release accordingly.
  * Generate new GUID for Chaskis/Install/windows/Product.wxs.template.  Update the Product ID.
  * Run ```scons template``` in the root of the repo.  This will 
  * Run ```scons install save_checksum=1```.  This will produce the MSI file.
  * Run ```scons template``` again so the chocolatey file is updated correctly.
  * Run ```scons unit_test``` and ```scons_regression_test``` and ensure all tests pass.
  * Run the Installer at Chaskis/Install/windows/bin/x64/Release/ChaskisInstaller.msi.
  * Ensure everything installs correctly.  Make sure all files appear in C:\Program Files\Chaskis
  * Do a sanity check, make sure Chaskis.exe runs as expected.
  * Start the Chaskis service, make sure it works.
  * Uninstall Chaskis, ensure everything is gone from C:\Program Files\Chaskis.
  * Upload the .msi to the server located at https://files.shendrick.net/projects/chaskis/releases/VERSION/ChaskisInstaller.msi
  * Also upload the sha256 file to the same directory at the server.
  * Ensure the checksums match by running ```sha256sum ChaskisInstaller.msi``` on the server.
  * Commit and push.


## Debian
  * Pull the latest.
  * Run ```scons unit_test``` and ```scons regression_test``` to ensure the build works correctly.
  * Run ```scons install save_checksum=1```, this will build the .deb file.
  * Run ```scons template``` so arch's PKGBUILD and Fedora's spec files get updated
  * Command and push.
  * Upload .deb file and checksum file to server

## Arch Linux:
  * Pull
  * Run ```scons pkgbuild no_dotnet=1```
  * If it all works, save the checksum file to SavedChecksums and upload the PKGBUILD and .SRCINFO to the AUR repo.

### Fedora:
  * Kick of COPR build

## Final Steps
  * TAG
  * Open AppVeyor at [https://ci.appveyor.com/project/xforever1313/chaskis](https://ci.appveyor.com/project/xforever1313/chaskis).  Download both chaskis.0.3.0.nupkg and ChaskisCore.0.3.0.nupkg
  * Go to the download location, and run ```choco install chaskis -s .\``` as admin in powershell.  Make sure everything was installed in the right location.
  * Uninstall chaskis by running ```choco uninstall chaskis```.  Make sure everything was uninstalled.
  * Upload ChaskisCore.x.y.x.nupkg to Nuget (if it was updated).
  * Upload chaskis.0.3.0.nupkg to Chocolately
  * Make announcement on GitHub.
  * Update Social Media.