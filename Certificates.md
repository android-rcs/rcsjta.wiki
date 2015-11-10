# Certificates for development
The provisioning DM server and File Transfer content servers of the OrangeLabs integration platforms implement self-signed certificates for HTTPs secured access.
To install these certificates, place the crt files in the root /sdcard/ and install at: Settings -> Security -> Install from SD card.

1. Provisioning server
    * [DM server certificate](https://github.com/android-rcs/rcsjta/blob/tapi_0.9.0/data/certificates/provisioning/olabs-dmserver.crt)
2. File Transfer content servers
    * [NSN 9.2 + RCS8](https://github.com/android-rcs/rcsjta/blob/master/tapi_0.9.0/certificates/filetransfer/Cert_RCS8_NSN_92.crt)
    * [NSN 9.2 + RCS14](https://github.com/android-rcs/rcsjta/blob/master/tapi_0.9.0/certificates/filetransfer/CertRCS14NSN92.crt)