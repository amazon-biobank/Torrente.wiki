To build Torrente in Windows, get Microsoft Visual Studio Community.

And then, get the following tools and features through it installer:

# Visual Studio Community packages

- MSVC build tools v142 - VS 2019 C++ x86/x64
- MSVC build tools v142 - VS 2019 C++ x86/x64 with Spectre mitigation
- CMake tools for Windows C++
- MSBuild
- Template text transformer
- Update of redistributable C++ 2019 package
- Windows 10 SDK
- Core resources from C++
- ATL C++ v14.21 for v142 with Spectre mitigation (x86/x64)
- MFC C++ v14.21 for v142 with Spectre mitigation (x86/x64)
- ATL C++ most recent version for v142 with Spectre mitigation (x86/x64)
- MFC C++ most recent version for v142 with Spectre mitigation (x86/x64)

# VCPKG packets

And then, clone our vcpkg forked repo (or clone from vcpkg from microsoft if they already accepted our PR). Follow theses commands:

```
bootstrap-vcpkg.bat

vcpkg integrate install

vcpkg install <package>
```

- openssl:x86-windows-static
- boost-circular-buffer:x86-windows-static
- qt5-base:x86-windows-static (x64 is currently a broken package)
- qt5-svg:x86-windows-static
- qt5-tools:x86-windows-static
- qt5-winextras:x86-windows-static
- qt5-websockets:x86-windows-static
- libtorrent:x86-windows-static
- jsoncpp:x86-windows-static
- lyra2-file-encryptor:x86-windows-static

# CMakeSettings on Visual Studio

Toolchain Script:

`C:/path/para/o/vcpkg/scripts/buildsystem/vcpkg.cmake`

CMake build Arguments:

`DVCPKG_TARGET_TRIPLET="x86-windows-static" -DMSVC_RUNTIME_DYNAMIC=OFF`

Finally, start the build of Torrente.exe