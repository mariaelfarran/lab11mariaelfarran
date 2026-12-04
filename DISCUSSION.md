# Lab 11 Discussion - Maria El Farran

## Components of an MSI package
An MSI is an installer database that Windows Installer reads.
- **Directories** describe where files go. Here, HelloWorldMaria sits under Program Files.
- **Components** are the smallest units that are installed and removed. This package has three: the executable, the README and the help file.
- **Features** group components into what the user can choose to install. Here one feature holds all three components.

## Structure of a DEB package and its control file
A .deb holds a format version file, a control archive and a data archive.
The data archive contains the files with their install paths (/usr/local/bin, /usr/share/doc/myapp).
The control file holds the metadata dpkg uses: Package (name), Version, Section and Priority
(classification), Architecture (target CPU), Maintainer (contact) and Description.
