Once you've create a EC2 instance AWS generates a .pem ([Privacy-Enhanced Mail](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)) file. Those .pem files are basically container for cryptographic keys. This includes the key for your AWS instance. Let's use this key to log in.

## How to connect to the AWS machine via Putty (for Windows user)?
Putty does not support the native .pem file. 

1. Install putty (incl. puttygen) and open puttygen.

2. Grab the .pem file from the shared box.com Folder (link in WhatsApp group) and Load into puttygen. Go to Conversion > Import key and choose the .pem file. 

3. If you want you can choose Password. You need to **remember** it. Go to Conversions > Export Open SSH key and save it (e.g. id_rsa)

4. Open Putty paste the public DNS Adress (look for it in the AWS Management console) with the prefix ubuntu (e.g. ubuntu@<public_DNS_adress>). The public DNS adress may be changed after restarting the instance.

5. Go to Connection > SSH > AUTH > Private key file for authentication and browse your private file from 3.

6. Click connect

## How to add new user?
`adduser`


## How to connect to the AWS machine via X2go?

1. Install X2go Client [X2Go Client](https://wiki.x2go.org/doku.php/doc:installation:start) 

2. Open the Client and a add a new Connection with the following credentials:

- Session Name: Choose one

- Host: the public IP Adress from the AWS instance (look in the Management console)

- Login: ubuntu (Default) or your own username
- SSH-Port: 22
- RSA-/DSA-Key: Browse your file from Point 3 (How to connect to the AWS machine via Putty (for Windows user)?)
- Session type: MATE