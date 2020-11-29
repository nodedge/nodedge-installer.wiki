# Welcome to the nodedge-installer wiki!

This will explain how to release the binaries of Nodedge:

1. Upgrade nodedge Pypi package:
```
$ pip install --upgrade nodedge
```

2. Copy/Paste resources files of nodedge in the nodedge package location... Ahem, we need to improve that.

3. run main script

4. Run FBS::
```
$ fbs run
```
5. If everything still goes on, you can build the binaries::
```
$ fbs freeze
```
6. Try to launch built Nodedge::
```
$ ./target/Nodedge/Nodedge.exe
```
7. Currently resource files are not added to exe... so you need to copy/paste again resource in ./target/Nodedge/nodedge/

8. Now you can build the installer::
```
$ fbs installer
```
9. Finally you can add this installer in the [Github release resources](https://github.com/nodedge/nodedge/releases/):

10. Don't forget to update [website download link](https://www.nodedge.io):


11. Don't forget to be grateful with those who helped you publish Nodedge's new version! 
