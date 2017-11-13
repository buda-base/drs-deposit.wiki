This document-let explains how I build these pages. There are many ways to create and update a wiki. This is just how I did it:

1. I chose to replicate the wiki on my local machine. This is mainly because you can't just embed images into a doc. They have to be created locally as files. Also, there is no "draft" facility on the web Git repository. Building images and links locally allows for more freedom, with only one publish.
2. I run Windows 10, using the WSL (Windows Subsystem for Linux, which allows me to run the .sh script as written, on Ubuntu 16.04 or 17.10). I run Xming X server software, which allows me to run X clients on the WSL machine (you need to download separate apt packages for the apps. I use xfce4 and eclipse, and x-apps).  
3. My wiki editing development environment is on Windows, but the source files are on the WSL. I have bilateral access (where the user name is YrObdtSvt)


|Windows folders from Linux|Linux folders from Windows|
|-----|----|
|`/mnt/c/Users/YrObdtSvt`|`C:\Users\YrObdtSvt\AppData\Local\lxss`   |

The `lxss`directory above is the / file system. Each user is usually found at `/home/YrObdtSvt`

4. Image editing. I can do this from either Gimp (on my linux XFCE desktop) or Paint.net on my windows desktop. Both of them have an 'acquire' method that clips a selected region of the desktop. I prefer to do this from windows, because the destination images are in the wiki repository under windows.
5. Windows has the 'Atom' IDE, which allows you to edit Git repositories and the component files very easily. Here's a snapshot of the Atom project tree view:  ![Atom](images/Atom.png)
6. The Atom IDE has a Markdown Writer plugin which can automatically create a JPG file to insert into an image link.
