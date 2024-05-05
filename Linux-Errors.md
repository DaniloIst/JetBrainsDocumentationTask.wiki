# Possible Linux issues

## Missing Libraries

* If Anki fails to start, please run it from a terminal with ```anki```. If it says a library is missing, please install it and try again.

* If it complains about no platform being available, please start Anki with the following line: ```QT_DEBUG_PLUGINS=1 anki```

* It will show the missing libraries which you can install with apt-get or something similar.

***

## Display Issues on Linux

### Qt5

* Hardware acceleration defaults to off. Enabling it in the preferences screen and restarting Anki may make Anki’s interface more responsive, but some users may experience missing menubars, blank windows, or crashes when it is enabled, blank windows may also be caused by Blank Main Window ( error explanation below ).

* If you're unable to open Anki, you can adjust the driver in a terminal, by writing either auto or software into ~/.local/share/Anki2/gldriver. Please note that if you’re using nouveau, it is known to be buggy, and it only supports software mode.

### Qt6

* Hardware acceleration defaults to on. If you experience blank screens or display issues, you can try enabling software rendering using the terminal:  ``` echo software > ~/.local/share/Anki2/gldriver6 ```

*** 

##  Blank Main Window

* Some Linux distros have recently updated glibc. Recent versions break the web toolkit that Anki is built on, causing Anki's main window to appear blank.

* Solutions:
  1. Install the latest Qt6 version of Anki, which uses an updated toolkit by clicking [here](https://apps.ankiweb.net/)

  2. Read on of the workarounds on the following threads:

      * [1](https://forums.ankiweb.net/t/another-blank-main-window-solution-for-linux/32835) 
      * [2](https://forums.ankiweb.net/t/please-use-file-import-popup-on-startup/14695)
      * [3](https://forums.ankiweb.net/t/setting-disable-seccomp-filter-sandbox-by-default-on-linux/13765)
      * [4](https://forums.ankiweb.net/t/fedora-35-and-anki-2-1-47-updates-with-blank-anki-window/13431/11)

      
