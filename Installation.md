### Installing

To install the library, first clone the git repository with:

```shell
$ git clone https://github.com/cvikupitz/libcds.git
```

Navigate to the cloned repository's root folder, then run the following Make commands:

```shell
$ make all
$ make install
```

If you do not have permissions on your machine for make to install the libraries in the default path, you may specify the installation path you want by editing the following macro in the Makefile:

````makefile
INSTALL_PATH?=/usr/local   # Change this to whatever path you want
````

### Uninstalling

If you want to uninstall the library from your machine, run the uninstall target command as such:

```shell
$ make uninstall
```

### Compiling & Linking



### Running the Test Files

