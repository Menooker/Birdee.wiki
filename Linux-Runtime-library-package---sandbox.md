Enter the link and click "下载"

[Birdee Libraries](http://pan.baidu.com/s/1bp0tSpL)

The Pre-built binary of Birdee on Linux is built on Ubuntu 12.04. For some distribution of Linux like CentOS, the Birdee binary may depend on some system libraries with a too-high version. To solve this problem, we provide a runtime library package with all 'so' files needed by the Pre-built binary of Birdee. You can copy the libraries required to the directory that stores shared libraries of the system. 
Also, if you don't want to change the version of your system's libraries, you can use the runtime sanbox in this package. The sandbox is designed for CentOS x64, but for other distributions of Linux, you can rename the directories of 'lib' and 'lib64' to the corresponding directories in your local root directory to fit the package to your own OS. The sandbox provides an runtime environment for Birdee without having to replace important libraries of the OS (like glibc,ld-linux) by using 'chroot'. To use the sandbox, firstly copy the Birdee binary to the package directory.

```bash
cp Birdee /home/mmmmmm/Birdee/Birdee
```

You need to switch to the directory of the library package.

```bash
cd /home/mmmmmm/Birdee/Birdee
```

Then run "install.sh"

```bash
sh install.sh
```

Finally make sure you are the root user and run "run.sh"
```bash
sh run.sh
```

A new bash process is created. In this bash, you can run Birdee without any dependency error.
```bash
Birdee -e 1.dkm 1.bde
```
Note that any modification under this sanbox bash will be redirected to the package directory "Birdee"