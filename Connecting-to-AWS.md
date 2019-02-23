Once you've create a EC2 instance AWS generates a .pem ([Privacy-Enhanced Mail](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)) file. Those .pem files are basically container for cryptographic keys. This includes the key for your AWS instance. Let's use this key to log in.

## How to connect to the AWS machine via Putty (for Windows user)?
Putty does not support the native .pem file. 

1. Install putty (incl. puttygen)

2. Choose RSA and 2048 for the number of bits. Grab the .pem file from the shared box.com Folder (link in WhatsApp group). You need to choose All files (\*.\*) next to the file name field. 

3. You need to choose a password and **remember** it and choose **Save private key**

4. Open Putty paste the public DNS Adress (.txt file box.com folder) with the prefix ubuntu (e.g. ubuntu@<public_DNS_adress>)

5. Go to Connection > SSH > AUTH > Private key file for authentication and browse your private file from 3.

6. Click connect

## How to add new user?