### Working with AWS S3
For our Projects we use S3 to share Data across Dev Environments. Every developer has access through the AWS CLI and Management Console. You are free to upload whatever you want.


## Connecting with the S3 Bucket
1. Go to the AWS Management Console and open IAM > User and click on your user
2. Open Security credentials
![](https://github.com/boostaz/Qpp/blob/master/AWS_Security_Credentials.PNG)
3. Click on Create Access Key and save the file (remember the folder)
4. Connect to your AWS instance and open the terminal
5. Put in the command `aws`, the help menu should appear (if not you need to install AWS CLI)
6. Type `aws configure` and paste information from 2. (plus region = eu-central-1)
7. Put in the command `aws s3 ls s3://boostaz/` you should see the content of the S3 bucket
8. Make a directory in your home dir
9. Put in the command `aws s3 sync s3://boostaz .`
