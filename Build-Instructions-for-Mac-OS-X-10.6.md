## System Requirements 
- Mac OS X 10.6.8 Snow Leopard
- 4GB RAM or more
- 64-bit processor

## Build Instructions
1. Download and install Xcode 3.2.6 from Apple
2. Download and install the MacPorts package manager
3. In a terminal, run `sudo port install clang-16 ld64-latest yasm python27 git`
4. Run `sudo port select --set python2 python27`, `sudo port select --set python python27`, `sudo port select --set clang mp-clang-16`
5. Download the PowerFox source code using Git: `git clone https://github.com/jazzzny/powerfox-browser`
6. Enter the source directory and run `git submodule init` and `git submodule update`
7. Create a `.mozconfig` file from one of the samples on the wiki
8. Run `./mach build`