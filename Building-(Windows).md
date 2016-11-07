1. Install [ANT](https://ant.apache.org/bindownload.cgi)
2. Install [Apache Flex SDK](http://flex.apache.org/)
3. Specify environment variables:
  - **JAVA_HOME** - path to JDK (also add to PATH)
  - **ANT_HOME** - path to ant.bat (also add to PATH)
  - **FLEX_HOME** - path to Flex SDK
  - **FLASH_PLAYER_EXE** - path to flash standalone exe (for unit tests)
4. Clone [domwires-builder](https://github.com/CrazyFlasher/domwires-builder) to the same parent folder
5. Open CMD and target to **/domwires/build/ant/** folder
6. Type **ant** and build process will start
7. When build finish with success result, all modules with documents will appear here: **domwires/out/swc/**