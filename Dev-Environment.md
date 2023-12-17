Here's a list of Dev Environments that can used to build projects for the PlayStation Classic


# Docker

* Requires Docker Desktop to be installed

### mmc-crosscompiler

* Mod My Classic's docker image
* Has outdated packages list
* glibc 2.24

* Pull

```
docker pull modmyclassicdocker/mmc-crosscompiler
```

* Start Image (This will create a new container)

```
docker run -it modmyclassicdocker/mmc-crosscompiler
```

* Start a stopped container 

```
docker start -i CONTAINER_ID_OR_NAME_HERE

```

* While image is running how to switch build environment to PlayStation Classic (armhf)

```
. classic_set_env_psc_6
```

Can also try using:

```
touch /usr/bin/arm-linux-gnueabihf-g++
```

# Virtual Box

* Needs Oracle VM VirtualBox

### RK3326 Dev Environment

* [Image](https://forum.odroid.com/viewtopic.php?p=306185#p306185)
* Has arm32 chroot
* glibc version 2.28 (May cause issues)
* Simply start the arm32 chroot and start build. 
* Username/password
```
dev/dev
```