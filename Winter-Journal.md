# Journal Info
Hi! This is my journal which I plan to update whenever I work on projects or anything related to my internship. This winter, I am continuing to attend Chinese language classes at the National Taiwan University, but my class is now from 8:20 AM to 11:10 AM. I plan to come to work every day from at least 2:00 PM to 6:00 PM. Every Tuesday, I will participate in the two-hour planning meeting from 2:30 PM to 4:30 PM.

### Winter Dec '23 - Feb '24
- Week 1: Learning how to use GitHub Action to learn CI/CD principles and deploy my previous fall Django project to an AWS EC2 server.

## Format
Each entry will be formatted by date, work done, and a short description

### 12/4/23
- This is my first day back in the office after my short winter break! I met with Len to discuss my internship plan, and we have come up with 4 topics to cover in the next month: Deploy my previous website to an AWS EC2 server with Github Action, implement MongoDB with my website, implement a user id and password system to access information on the website, and finally develop an S3 server to use with Github Action. My goal for today is to begin researching what GitHub action is.

### 12/5/23
- I have read through the GitHub documents about using GitHub actions, and I created a separate repository to test how to implement different actions by "push", "pull", and different other triggers such as pushing to a specific branch.

### 12/6/23
- I have started developing my code on my GitHub repo and outlined a quick high level plan for the rest of the week.
1. Copy Django code from the previous repo to this current repo
2. Create a job in my action.yml file that connects to the AWS EC2 server
3. Once SSH is successful, copy files from GitHub to EC2 (only for files that were changed)
4. Check to make sure the files were copied successfully
5. migrate files in Django and run server (activate python shell .env to run server)
6. Check to see if website is running. if not throw error
7. stop the server, deactivate the Python shell exit EC2.

### 12/7/23
- Today, I began working on my deploy.yml code, and I had a lot of issues connecting to the EC2 server using SSH. I tried a ton of different methods that I found online because I wanted to use my code rather than a pre-existing workflow. I finally consulted with ChatGPT and created code that could access the EC2 server, zip all of the GitHub files, and copy them to the EC2. I had a lot of trouble trying to unzip the files once they are copied to the EC2, so I plan to work on that tomorrow.

### 12/11/23
- Today, I hope to successfully deploy my website through ssh and update my website every time I push to my 'test' branch. My main problem is still trying to unzip my files properly, so that will be my first step. If I have time, I will try to run a few test cases to see if my files were uploaded properly. EDIT: I have successfully deployed my code on GitHub!

### 12/12/23
- Today, we had out 2-hour weekly meeting, and we discussed VPC's and other network-related topics. I also was invited to Jira and given 3 assignments related to MongoDB. My first task for the 13th is to connect MongoDB with Django.

### 12/13/23
- Today, I finalized my deploy script to both run my Django web application on the AWS EC2 server, and I also added a second job that will check to make sure the web application is reachable. After completing this, I then began working on a Python file to connect MongoDB to Django and also created a very simple HTML file to display all of the collections in the MongoDB database.

### 12/14/23
- I have spent most of the day trying to connect to MongoDB, and it has been a struggle to figure out why I am unable to connect. I first realized something was wrong when I had a lot of trouble connecting to the database through my python shell environment within Django. I then installed Mongosh to try and connect, and I was still unable to connect to the database. UPDATE: I was finally able to connect to the MongoDB server! It seemed to have been a network setting issue where I was not allowed to connect.

### 12/15/23
- After having many issues connecting to MongoDB, I was finally able to begin learning MongoDB CRUD functions and begin developing a website to query information from my MongoDB database. I soon realized Django is not built with MongoDB in mind, so I had to comment out certain parts of the settings.py file such as which database I would use (Django's database structure is ORM). This means I cannot use Django models, but this allows me to take advantage of storing a lot of information without having to develop a SQL database structure.

### 12/18/23
- Today, I finished my work connecting Django to a MongoDB Database and implementing CRUD in my web app. I spent most of the day debugging my HTML code for the search bars and testing different Pymongo commands in a Python shell. Unfortunately, I was not able to complete CI/CD testing because I was unable to connect to the EC2 server I work off of.

### 12/19/23
- Today, I fixed some bugs on my CRUD functions in my Django web app, and I began working on a new assignment which is to create HTTP APIs for Account and Password Management. There are two parts to it: develop an API to create an account and then develop a second API to verify the account and password.

### 12/20/23
- Today, I have spent most of my time learning about how URIs are constructed, how HTTP methods work, and reading JSON files. I read a lot of Django's documentation about HTTP requests, and I am starting to feel comfortable with implementing my RESTful HTTP APIs. I have created the APIs to both create a new account and log-in, but I have not yet done testing. I plan to use Pytest or Postman to do unit testing.

### 12/21/23

### 12/27/23

### 12/28/23
- Today, I successfully created a docker image, and I also learned how to use gitkraken instead of typing in the terminal which is what I had been doing. I did not know about squashing git commits, so learning about this made my repo appear much cleaner.

### 12/29/23

### 1/10/23
- I began to work on creating a UI to access the MongoDB server and query information. I am creating the website through Django as a Django Web App.

### 1/11/23
- 