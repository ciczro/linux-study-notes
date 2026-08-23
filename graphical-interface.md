# Graphical Interface 

If you've used Windows or macOS before, you already understand the basic idea behind a graphical desktop: you interact with your system through windows, icons, menus, and a pointer rather than by typing commands. 
Linux works the same way, and getting comfortable with its graphical environment will feel familiar faster than you might expect. 

## How the Graphical Desktop Loads

On GNOME-based systems, including Ubuntu, Fedora, and RHEL, the default display manager is GDM3 (GNOME Display Manager). 
KDE-based systems use SDDM (Simple Desktop Display Manager) on modern installations; older documentation may reference KDM as KDE's display manager, but KDM has been discontinued and replaced by SDDM on current distributions.

The display manager relies on a display server, the software that handles communication between your hardware and the graphical applications you run. 

Historically, this role was filled by the X Window System. 
Its successor is **Wayland**, which takes a more modern and architecturally cleaner approach to the same role. 
Wayland is now the **default display server** on most distributions, including Ubuntu 22.04 and later, Fedora, and RHEL. 

For everyday use, the transition from X11 to Wayland is largely transparent. The desktop looks and behaves the same. The main differences are architectural: improved security, better support for high-resolution displays, fractional scaling, and more responsive input handling. 

## Desktop Environment 

One aspect of Linux that often surprises users coming from Windows or macOS is that the desktop itself is not a fixed component of the operating system. It is a separate, interchangeable component called a desktop environment, and there are several to choose from. **It is even possible to install and switch between multiple desktop environments on the same system**. This is one of Linux's defining characteristics, and one of the first things that sets it apart from other operating systems.

Every desktop environment is built around two core components:

1. Session Manager (starts and maintains the elements of the graphical session)

2. Window Manager (controls how windows are displayed, moved, resized and decorated on the screen)

**GNOME** is the most widely deployed desktop environment in the Linux ecosystem and is the default on all of these distributions. 
Ubuntu 24.04, for example, ships with GNOME 46. 

## Managing Files with the File Manager

Every major Linux desktop environment includes a graphical file manager, the equivalent of File Explorer on Windows or Finder on macOS. 
On GNOME-based distributions, this application is called **Files** (technically known as **Nautilus**), and it is the tool you will use most often for everyday file management tasks. 
KDE Plasma uses Dolphin, and Cinnamon uses Nemo.

### Opening the File Manager

The file manager can be launched in several ways:

1. Select its icon in the application dock or sidebar; it typically resembles a file cabinet and is labeled **Files**

2. Search for "Files" in the Activities Overview (GNOME) on your distribution's application launcher. 

3. Open it from the command line by typing nautilus (on GNOME-based systems)

> **Personal note:** on Kali Linux, the `nautilus` command may not be available by default even though Kali is GNOME-based — worth checking with `which nautilus` before assuming it's installed.

### Understanding the Home Directory

Every user account on a Linux system has a dedicated home directory, typically located at /home/username (for example, /home/student). This is your personal space on the system. Files you create and save are stored here by default, and no other standard user account can access it without permission.

When an account is created, either during installation or when a new user is added later, a standard set of subdirectories is automatically created within the home directory.

- Documents: for personal files & documents
- Downloads: default destination for files downloaded from the internet
- Desktop: files placed here appear on the desktop
- Pictures, Music, Videos: media folders 

