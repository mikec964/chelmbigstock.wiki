### Your first MapReduce step by step

[Link to AWS tutorial](http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-get-started-count-words.html)  
[Link to materials for the hands-on session we had](https://drive.google.com/folderview?id=0B8VbXb98jmdKRWxEY2RtblNQSGs&usp=sharing)  
  
  
### Install s3cmd on an EC2 VM
To acceess your S3 storage easily from EC2, install `s3cmd` on your EC2.  
  
1. From a bash shell on an EC2 VM, run this command:  
`$ curl -L -O http://sourceforge.net/projects/s3tools/files/s3cmd/1.5.0-rc1/s3cmd-1.5.0-rc1.tar.gz`  
This creates s3cmd-1.5.0-rc1.tar.gz in the current directory.
2. To extract the tar.gz, run  
`$ tar -zxvf s3cmd-1.5.0-rc1.tar.gz`  
This creates a new directory s3cmd-1.5.0-rc1.
3. Go to the directory  
`$ cd s3cmd-1.5.0-rc1`
4. Install s3cmd  
`$ sudo python setup.py install`
5. Configure s3cmd  
`$ s3cmd --configure`  
s3cmd asks some questions:
 1. Access Key: enter your AWSAccessKeyId
 2. Secret Key: enter your AWSSecretKey
 3. Encryption password: whatever you like
 4. You can skip the rest of questions by hitting the enter key
6. All set!