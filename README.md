# Static Website Hosting Using S3 and CloudFront #
## 1. Introduction ##
In this practical, I hosted a simple static website using Amazon S3 and then used Amazon CloudFront to distribute the website.
I created an S3 bucket and uploaded my website files into it. After that, I enabled static website hosting and configured the bucket so that the website could be accessed  through the internet. I then created a CloudFront distribution and connected it to my S3 website.
## 2. Creating the S3 Bucket ##
I started by logging into my AWS Management Console and opening Amazon S3.
I clicked Create bucket and gave my bucket a unique name:
234demo
![My screenshot](images/Screenshot%20(24).png)
### 3. Uploading My Website Files ###
After creating the bucket, I went to the Objects section and uploaded my website files.
The most important file was:
index.html
This is the main page of my website.
I also uploaded the images as required.
![my screenshot](images/Screenshot%20(27).png)
### 4. Enabling Static Website Hosting ###
Next, I needed to tell S3 that I wanted to use the bucket to host a static website.
I went to:
#### S3 → My Bucket → Properties ####
Then I found Static website hosting and clicked Edit.
I enabled static website hosting and selected:
Host a static website
For the index document, I entered:
index.html
I then saved the changes.
After saving, AWS provided a website endpoint that I could use to access the website.
My S3 website endpoint was:
![my screenshot](images/Screenshot%20(28).png)
### 5. Adding the Bucket Policy ###
After enabling website hosting, I needed to allow people to access the website files.
I went to:
Permissions → Bucket policy
and opened the policy editor.
I added a policy that allows anyone to read the objects in my bucket.
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::234demo/*"
    }
  ]
} 
```
Basically, the policy allows users to read the website files, which is necessary for the website to load when someone visits it.
![my screenshot](images/Screenshot%20(29).png)
### 6. Testing the S3 Website ###
After setting everything up, I opened the S3 website endpoint in my browser to see if it worked.
The website loaded successfully, so I knew that the S3 static website hosting was working.
![my screenshot](images/Screenshot%20(30).png)
### 7. Setting Up CloudFront ###
After getting the website working with S3, I moved on to Amazon CloudFront.
CloudFront is basically used to deliver website content to users through a CDN(content delivery network). Instead of users always having to get the files directly from my S3 bucket, CloudFront can cache the files and deliver them from locations closer to the users.
### 8. Creating the CloudFront Distribution ###
I opened Amazon CloudFront from the AWS Console and created a new distribution.
During the setup, I configured my S3 website as the origin.
The origin is basically where CloudFront gets the website files from, which in my case was my S3-hosted website.
![my screenshot](images/Screenshot%20(31).png)
### 9. Configuring the CloudFront Distribution ###
I configured the distribution settings and made sure that CloudFront knew where to get my website files from.
![my image](images/Screenshot%20(32).png)
### 10. CloudFront Domain Name ###
After creating the distribution, AWS gave me a CloudFront domain name.
Mine was:
d2rngdjlm88onh.cloudfront.net
I used this address to access my website through CloudFront.
![my image](images/Screenshot%20(33).png)
### Testing the CloudFront Website ###
Finally, I opened my CloudFront URL in the browser using my distribution domain name.
The website loaded successfully
![my image](images/Screenshot%20(35).png)
### 12. How the Whole Setup Works ###
After completing everything, my setup basically looked like this:
             My Website
                  ↓
              CloudFront
                  ↓
                 S3
                  ↓
             index.html
S3 is where I stored the website files, while CloudFront was used to distribute the website content.
### 13. Conclusion ###
In this practical, I learned how to host a static website using Amazon S3. I created a bucket, uploaded my website files, enabled static website hosting, and added a bucket policy so that the website could be accessed.
After getting the S3 website working, I created a CloudFront distribution and connected it to my S3 website. I then tested the CloudFront URL and confirmed that the website was working.
Plus I disabled the distribution after everything.
![my image](images/Screenshot%20(36).png)
