Make sure Linux distribution specific build-essential / 'Development Tools' package, git and cmake are installed. 
```
cd [your working directory/repo collection/whatever]
git clone https://github.com/ak5k/reablink
cd reablink
cmake -B ./build/ -DCMAKE_BUILD_TYPE="Release"
cmake --build ./build/ --config "Release"
```
ReaBlink is built into `./build/source/reaper_reablink-{architecture}.so`.