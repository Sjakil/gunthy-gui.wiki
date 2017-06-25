As of version 0.94, SSL can be enabled. You can find the option to enable it in the GUI configuration.

Once enabled, the GUI will look for existing certificates in the directory "./certs/". It will look for following files:

- ./certs/cert.pem
- ./certs/key.pem

If these file are not found, it will try to generate self-signed certificates and save them to the directory mentioned before. This will require [OpenSSL](https://www.openssl.org/) installed on the system and available in the system path.

If you have certificates that don't have the .pem extension, you can find help converting them on [Stack Overflow](https://stackoverflow.com/questions/13732826/convert-pem-to-crt-and-key).