## Work in progress  

####Assumptions
By default, all libraries mentioned below (except Windows/DirectX SDK) are assumed to be in directory
defined by `XRAY_16X_LIBS` environment variable.  
Game root (will be referred in this guide by _$game_root$_) is assumed to be in directory defined by `XRAY_16X_GAME` environment variable.  
Repository root where this code is cloned will be referred by _$engine_root$_     
####Libraries  
To build X-Ray Engine you'll need following libraries:
* OpenAutomate: https://developer.nvidia.com/openautomate
* NVAPI: https://developer.nvidia.com/nvapi
* libjpeg: http://sourceforge.net/projects/libjpeg
  - Use "jpeg" as project root directory name for compatibility with CxImage
* zlib: http://zlib.net
* BugTrap: https://github.com/nitrocaster/BugTrap
* FreeImage: http://freeimage.sourceforge.net
* FreeMagic
* libogg-1.1.4: http://xiph.org/downloads
* libtheora-1.1.1: http://xiph.org/downloads
* libvorbis-1.2.3: http://xiph.org/downloads
* Autodesk Maya 2008/2009 SDK
* Autodesk 3DS Max 6.0 SDK
* Windows SDK: http://www.microsoft.com/en-us/download/details.aspx?id=8279
* DirectX SDK June 2010: http://www.microsoft.com/en-us/download/details.aspx?id=6812
  - replace dxguid.lib with the one from Windows SDK
    (for DirectPlay GUIDs)

Thanks to [@nitrocaster](https://github.com/nitrocaster) you can download all these libraries with compiled binaries (except Windows/DirectX SDK) from here:
https://dl.dropboxusercontent.com/u/63973281/dev/xray/xray-16-libraries.7z  


####Setup:
- Install S.T.A.L.K.E.R Call of Pripyat
- Install patch 1.6.02 (only for russian locale, worldwide release should have it included):
  http://cop.stalker-game.ru/?page=patches#2
- Download and unpack archive with libraries
- Create bin_dbg and bin_rel folders in _$game_root$_    
- Copy following files from bin to bin_dbg and bin_rel:
  - dbghelp.dll
  - eax.dll
  - wrap_oal.dll
- Copy following files from bin to bin_dbg\dedicated and bin_rel\dedicated:
  - eax.dll
  - wrap_oal.dll
- For bin_rel:
  - Copy BugTrap.dll from %XRAY_16X_LIBS%BugTrap\Bin
- For bin_dbg:
  - Copy BugTrap**D**.dll from %XRAY_16X_LIBS%BugTrap\Bin and rename it to BugTrap.dll
- Rename bin to bin_org
- Create soft link to /gamedata in _$game_root$_:
  `$ mklink /D %XRAY_16X_GAME%gamedata _$engine_root$_\res\gamedata`  
