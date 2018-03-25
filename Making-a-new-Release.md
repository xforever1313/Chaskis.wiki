These are the steps for making a new release.

  * Update ChaskisCore version if needed (currently located in Chaskis/ChaskisCore/IrcBot.cs under VersionString).
  * Update Chaskis version (ALWAYS need to do this.  Located in Chaskis/Chaskis/Chaskis.cs under VersionStr).
  * Update ALL touched plugins since the previous release accordingly.
  * Generate new GUID for Chaskis/Install/windows/Product.wxs.template.  Update the Product ID.
  * Run template.ps1 in the root directory.
  * Open ChaskisInstaller.sln
  * Select "Release" for the target.  Compile for x64.
  * Go to Build -> Build
  * Run All Unit Tests, ensure they all pass.
  * Run the Installer at Chaskis/Install/windows/bin/x64/Release/ChaskisInstaller.msi.
  * Ensure everything installs correctly.  Make sure all files appear in C:\Program Files\Chaskis
  * Do a sanity check, make sure Chaskis.exe runs as expected.
  * Start the Chaskis service, make sure it works.
  * Uninstall Chaskis, ensure everything is gone from C:\Program Files\Chaskis.
  * Go into the folder that contains the MSI, run ```checksum.exe -t=sha256 .\ChaskisInstaller.msi > Chask
isInstaller.msi.sha256```
  * Open Chaskis/Install/chocolately/package/tools/chocolatelyinstall.ps1, and set ```checksum64``` to the value in ChaskisInsatller.msi.sha256
  * Upload the .msi to the server located at https://files.shendrick.net/projects/chaskis/releases/VERSION/ChaskisInstaller.msi
  * Also upload the sha256 file to the same directory at the server.
  * Ensure the checksums match by running ```sha256sum ChaskisInstaller.msi``` on the server.
  * Commit and push.
  * Open AppVeyor at [https://ci.appveyor.com/project/xforever1313/chaskis](https://ci.appveyor.com/project/xforever1313/chaskis).  Download both chaskis.0.3.0.nupkg and ChaskisCore.0.3.0.nupkg
  * Go to the download location, and run ```choco install chaskis -s .\``` as admin in powershell.  Make sure everything was installed in the right location.
  * Uninstall chaskis by running ```choco uninstall chaskis```.  Make sure everything was uninstalled.
  * Tag Release in GIT.
  * Update PKGBUILD bu downloading https://github.com/xforever1313/Chaskis/archive/VERSION.tar.gz.  Get the sha256sum of it, and put it in the "sha256sums" in PKGBUILD
  * Log into an arch linux system, make the package by running "makepkg" in the directory of the PKGBUILD file in git to ensure it works as expected.
  * Copy the PKGBUILD file to the chaskis-aur repo.  Run ```makepkg --printsrcinfo > .SRCINFO```.  Commit and push to the AUR.
  * Upload ChaskisCore.x.y.x.nupkg to Nuget (if it was updated).
  * Upload chaskis.0.3.0.nupkg to Chocolately
  * Upload PKGBUILD to AUR.
  * Make announcement on GitHub.
  * Update Social Media.