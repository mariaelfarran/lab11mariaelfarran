# Hello World - Maria El Farran

## Windows executable and MSI (built in an Ubuntu container: apt-get install g++-mingw-w64-i686 wixl msitools)
    i686-w64-mingw32-g++ -static -o helloworld.exe main.cpp
    wixl -o helloworld_Maria_ElFarran.msi Package.wxs
Install on Windows: msiexec /i helloworld_Maria_ElFarran.msi /qb
Run: "C:\Program Files (x86)\HelloWorldMaria\helloworld.exe"

## Linux executable and DEB
    gcc -o helloworld helloworld.c
    mkdir -p myapp/DEBIAN myapp/usr/local/bin myapp/usr/share/doc/myapp
    cp helloworld myapp/usr/local/bin/
    cp README.md user_guide.txt myapp/usr/share/doc/myapp/
    cp control myapp/DEBIAN/
    dpkg-deb --build myapp helloworld_Maria_ElFarran.deb
Install: sudo dpkg -i helloworld_Maria_ElFarran.deb
Run: helloworld
# lab11mariaelfarran
