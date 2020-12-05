These are the steps for making a new release.

  * Update ChaskisCore version if needed (currently located in Chaskis/ChaskisCore/Chaskis.Core.csproj in the Version tag).
  * Update Chaskis version (ALWAYS need to do this.  Located in Chaskis/Chaskis/Chaskis.cs under VersionStr).

## On Windows:
  * Update ALL touched plugins since the previous release accordingly.
  * Generate new GUID for Chaskis/Install/windows/Product.wxs.template.  Update the Product ID.
  * Run ```cake --target=template``` in the root of the repo.  This will update all releases in the correct spot.
  * Commit & Push
  * Ensure docker desktop is running and set to Windows.
  * Run Jenkins
  * Ensure everything is pushed
  * Create Tag
  * Push Tag
  * Push docker containers

## On Raspbian
  * Checkout git repo
  * Run "docker build -t xforever1313/chaskis.raspbian -f Raspbian32Runtime.Dockerfile ."
  * Run "docker tag xforever1313/chaskis.raspbian:latest xforever1313/chaskis.raspbian:version"
  * Push container