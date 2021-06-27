# Windows packaging installer instructions

Torrente uses [NSIS](https://nsis.sourceforge.io/Download) as the windows installer packager solution. The involved files may be found inside `dist` folder. In order to NSIS appropriately execute the packager scripts `.nsi`, three plugins must be installed that are already inside the `dist` folder.

## Installing the NSIS plugins

To install these plugins, extract its contents and then put their `.dll` files in the correspondents `NSIS/Plugins/x86-ansii` or `NSIS/Plugins/x86-unicode`. The `NSISFirewall` dll for x86-unicode is `NSISFirewallW.dll`.

Transfer the UAC.nsh to `NSIS/Include`.

After these steps, you'll have NSIS plugins installed.

## Preparing packaging

In order to package the solution, copy the `payfluxo.exe`, `torrente.exe` and `torrente.pdb` to the `dist/` folder. These are the files that the installer will package.

## Generating installer

In NSIS, load the script `torrente.nsi`. After that, a `setup_torrente_version.exe` may be found inside the folder.