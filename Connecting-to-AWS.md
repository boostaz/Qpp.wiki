Once you've create a EC2 instance Amazon generates a .pem ([Privacy-Enhanced Mail](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)) file. 

## How to connect to the AWS machine via Putty (via default user)?
1. Install putty (incl. puttygen)

2. Grab the .pem file from the shared box.com Folder

3. Open puttygen and genere a private key file (you need to choose a password and **remember** it)

4. Open Putty paste the public DNS Adress (look for .txt file in box.com folder) with the suffic ubuntu (e.g. ubuntu@<public_DNS_adress>)

5. Go to Connection > SSH > AUTH > Private key file for authentication and browse your private file from 3.

6. Click connect

## How to add new user?