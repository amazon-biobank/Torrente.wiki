# How to install Torrente

The most recent releases for torrent may be download on our [Release Page](https://github.com/amazon-biobank/Torrente/releases). We always package a Windows NSIS installer option and a Debian pkg installer. Here in this page you can follow our instructions to install Torrente on both OS.

## Installing on Windows

After downloading our installer, just execute the installer wizard and follow its instructions.

## Installing on Debian

After downloading our package, you can simply double click it and it will unpack the resources. You may use the alternative of installing it through command line:

```
sudo dpkg -i <package name>.deb
```

# How to use Torrente

When it start, Torrente also calls a CLI process called payfluxo. It's responsible for the micropayments extension while you are authenticated in Torrente.

To authenticate in Torrente, click in the user icon in the top-right corner of the GUI. To create a credential, visit the amazoniaweb website to get a certificate. Then, input the certificate file and the password to decrypt it. The authentication will be successful if the icon turn green and by clicking it again the values in the wallet are presented.

The top-left corner icon of a key is used to decrypt files as long that you have a .biobank key file bought from the keyguard service.

When creating a torrent, ensure to check the box to encrypt the file in order to generate the apropriate .biobank key file and register it in the keyguard service.