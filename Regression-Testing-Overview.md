[FitNesse](http://fitnesse.org/) is what powers Chaskis's automated regression testing.  To run the regression tests, you must have Java installed so FitNesse can be launched.

It is also recommended that [SCons](https://scons.org/) is installed as well.  SCons helps build everything to ensure your environment is set up to run regression tests.  SCons requires Python be installed.  In theory, our build scripts should work with either Python2 or Python3.

In the root of the Chaskis Repo, if you run ```scons launch_fitnesse``` from the command line, the Debug build of Chaskis will be built via MSBuild.  It will then setup a ```dist``` folder inside of the regression test directory, which will be the exact structure Chaskis will be when installed on a system for real.  The regression tests will call Chaskis from inside of this directory, NOT from inside of the ```bin``` folder of the Chaskis.exe project.

You should see a message that says ```Starting FitNesse on port: 10013``` from SCons.  When you see this, open a browser and go to ```localhost:10013```.  You'll see the FitNesse main page, and you can add/remove/run tests from it.

## FAQs

### Why create a dist folder?

We want to make sure that while running regression tests, the environment is as close to a real setup as possible.  If we were load plugin dlls from the ```bin``` folders of each project, that wouldn't match.  The ```bin``` folders may have extra or even missing dlls.  We want to ensure that when we package up Chaskis, we include all the required dlls so we don't get ```MissingMethodExceptions``` or plugins don't load.  This is also why each plugin has their own environment, to ensure each plugin has the right dlls packaged with it.

### How to change the port FitNesse runs on?

When running ```scons launch_fitnesse```, simply add ```scons port=xxxxx launch_fitnesse```.  The default port is 10013.

### How to run all regression tests at once?

Run ```scons regression_test``` on the command line in the repo root.  This will output a TestResults.html file that when opened in a web browser will show the results of the run.  FitNesse will return a non-zero status code if any test fails.