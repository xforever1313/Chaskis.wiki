These are the steps for making a new release.

  * Update ChaskisCore version if needed (currently located in Chaskis/ChaskisCore/IrcBot.cs under VersionString).
  * Update Chaskis version (ALWAYS need to do this.  Located in Chaskis/Chaskis/Chaskis.cs under VersionStr).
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
  * Commit.