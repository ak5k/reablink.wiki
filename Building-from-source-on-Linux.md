Make sure Linux distribution specific build-essential / 'Development Tools' package, git and cmake are installed. 
```
cd [your working directory/repo collection/whatever]
git clone https://github.com/ak5k/reablink
cd reablink
mkdir build
cd build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE="Release" ../
make
```
Newly built `reaper_reablink.so` file is placed into root directory of repository. Copy/move it into REAPER UserPlugins directory. If build type is `"Debug"`, it's placed directly into users REAPER UserPlugins directory. Unless you're developing source code and testing, you should do `"Release"` build. 