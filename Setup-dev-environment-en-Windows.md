We have recently port kiwix-build to work on Windows.
This page explain how to setup a development environment to build kiwix/openzim project on Windows.


## Installing dependencies

### Python

kiwix-build is written in Python. So you need to install Python.

Get the last version of Python here : https://www.python.org/downloads/
When installing be sure to check the option "Add python to PATH"

### Git

kiwix-build use git to clone repository.

Install Git from https://gitforwindows.org/
Same as for python, be sure to check the option "Add to PATH"

This is not strictly necessary but highly recommended, also install git-bash to have a better shell.
Instead explicitly stated, you can use git-bash instead of CMD/Powershell tool.
This documentation assume you are using git-bash and give command for it (shell format).
You can still use CMD/Powershell if you which to.

### Visual Studio

We don't use visual studio solution to build our project but we use msvc compiler.

Get the community version from https://visualstudio.microsoft.com/fr/vs/community/

You need to install only the component "Desktop development in C++" to have compiler installed. But you may want to install editor if you which too.

### Chocolatey

There is few other tools to install. We use chocolatey package manager to install them.

Install it following the instructions at https://chocolatey.org/install

One installed, launch a cmd and run
`$ choco install patch pkgconfiglite ninja`


### Install python package

I recommend to use a virtual env tool to install python packages.

Install meson using `python -m pip install meson`

### Install kiwix-build

Open a cmd and:
```
$ git clone https://github.com/kiwix/kiwix-build.git
$ pip install -e kiwix-build
```

## Launching kiwix-build.

To be able to run kiwix-build (and kiwix-build able to found msvc compiler), you must setup the env.

In application launcher, search for `x64 Native Tools Command Prompt for VS 2022` and launch it.
It will setup the env.
On done, from the open terminal, you can launch git-bash (`<git install path>/bin/git-bash.exe`) if you which.
You can close the `x64 Native Tools Command Prompt for VS 2022` window after launching git-bash.

Kiwix-build create a lot of directory when launch. I recommend you to create a working directory and launch kiwix-build from there:
```
$ mkdir WDIR
$ cd WDIR
$ kiwix-build <option>
```


### configuration

kiwix-build can build using different configuration. On Windows, and for now, only the config `native_static` is working.
So always pass the option `--config native_static`.

### Compile

To projects you can compile are `libzim`, `libkiwix`, `zim-tools` and `kiwix-desktop`.
`kiwix-tools` also exists but is broken. You can try to run it and fix kiwix-tools (PR are welcomed)

```
$ kiwix-build zim-tools --config native_static
```

kiwix-build will download all dependencies, setup sources and compile zim-tools and with all its dependencies.

Installed binary can be found in directory `BUILD_native_static/INSTALL/bin`.

### Hacking project.

You are free to modify code in `SOURCE` directory.
Our project (`libzim`, `libkiwix`, `zim-tools`, `kiwix-tools` and `kiwix-desktop`) are git cloned, so you can create branch, commit and so


When relaunching kiwix-build, it rebuild our projects. It can takes time and may be not necessary.
You can pass the option `--build-nodeps` to build only the project:
```
$ kiwix-build zim-tools --config native_static --build-nodeps
```