# Installing the Linux version of Anki

## Requirements

* The packaged version requires a recent 64-bit Intel or Amd Linux with glibc, and common libraries like libwayland-client and systems.
* If you have a different architecture for example ARM or AArch64 you will not be able to use a packaged version but you can use the Python wheels instead.

## Installation
 1. For Debian and derivatives such as Ubuntu and Chromebooks with Linux enabled, please run the following command before any installations.

     &nbsp; &nbsp;&nbsp; `sudo apt install libxcb-xinerama0 libxcb-cursor0 libnss3`
   
    1.1 If Anki fails to start after installing, you may be missing some libraries.
    
    1.2 If you're on Ubuntu 24.04 and Anki won't start, please read [this](https://forums.ankiweb.net/t/issues-running-on-ubuntu-24-04/40974) thread.

 2. Click the download button on the Anki website to go there click [here](https://apps.ankiweb.net/) it will take you to the next section where you can choose between -qt5 or -qt6 if you want to know the difference between these two versions click [here](https://github.com/DaniloIst/JetBrainsDocumentationTask/wiki/Qt5-vs-Qt6)

3. If zstd is not already installed on your system run this command: `sudo apt install zstd`.

4. Now locate to downloads directory and run the following command:

```
tar xaf Downloads/anki-2XXX-linux-qt6.tar.zst

cd anki-2XXX-linux-qt6

sudo ./install.sh
```
  &nbsp;&nbsp; 4.1. On some Linux systems, you may need to use this command `tar xaf --use-compress-program=unzstd`.

5. If you are having any problems click [here](https://github.com/DaniloIst/JetBrainsDocumentationTask/wiki/Linux-Errors)

