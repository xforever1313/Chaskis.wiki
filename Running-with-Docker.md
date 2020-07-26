# Choose the right image

Each operating system has its own docker image.  You'll want to pull the one that matches the operating system docker is running on:

* [![Windows](https://img.shields.io/docker/v/xforever1313/chaskis.windows?label=Windows&style=flat-square)](https://hub.docker.com/r/xforever1313/chaskis.windows)
* [![Ubuntu](https://img.shields.io/docker/v/xforever1313/chaskis.ubuntu?label=Ubuntu&style=flat-square)](https://hub.docker.com/r/xforever1313/chaskis.ubuntu)
* [![Raspbian](https://img.shields.io/docker/v/xforever1313/chaskis.raspbian?label=Raspbian&style=flat-square)](https://hub.docker.com/r/xforever1313/chaskis.raspbian)

# Configuring Chaskis

You need to make a folder on the host PC that the container will have access to.  Chaskis will read the configuration from this folder, along with write any data that needs to be persistent between runs.

Follow the instructions on the [Readme](https://github.com/xforever1313/Chaskis#configuration) on how to bootstrap a Chaskis configuration, and then edit the XML files to your hearts desire.  One thing to keep in mind, however, is the Chaskis Root in the container is ```/chaskis/.config/Chaskis``` on Linux docker images, and ```c:\Users\ContainerUser\AppData\Roaming\Chaskis``` on Windows. Plugin locations, however, are in the same location as on a host machine (```/usr/lib/Chaskis/Plugins``` on Linux, and ```c:\Program Files\Chaskis\Plugins``` on Windows).

# Running

To run, you need to bind the Chaskis Root on the host machine to the container, to do that, run:

On Linux:
```docker run --mount type=bind,source=/home/me/chaskisconfig,target=/chaskis/.config/Chaskis -it chaskis.ubuntu```

On Windows:
```docker run --mount type=bind,source=c:\Users\me\chaskisconfig,target=c:\Users\ContainerUser\AppData\Roaming\Chaskis -it chaskis.ubuntu```

# Troubleshooting

The most common issue is paths are not correct relative to the container's Chaskis Root.  Make sure paths in all configuration assumes the correct location of the Chaskis Root.