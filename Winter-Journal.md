# Journal Info
Hi! This is my journal which I plan to update whenever I work on projects or anything related to my internship. This winter, I am continuing to attend Chinese language classes at the National Taiwan University, but my class is now from 8:20 AM to 11:10 AM. I plan to come to work every day from at least 2:00 PM to 6:00 PM. Every Tuesday, I will participate in the two-hour planning meeting from 2:30 PM to 4:30 PM.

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

### 12/8/23

### 12/11/23
- Today, I hope to successfully deploy my website through ssh and update my website every time I push to my 'test' branch. My main problem is still trying to unzip my files properly, so that will be my first step. If I have time, I will try to run a few test cases to see if my files were uploaded properly. EDIT: I have successfully deployed my code on GitHub!