>>>>>>>>>**ASSIGNMENT 2**

**Problem Statement:**

**Create Multi-Factor Authentication (MFA) for account authentication**.



Procedure:

1. Login to AWS Console.
2. Click on account name → Select Security Credentials.
3. Scroll to MFA (Multi-Factor Authentication) section.
4. Click Assign MFA device.
5. Enter a unique device name.
6. Select Authenticator app → Click Next.
7. Install Google/Microsoft Authenticator on mobile.
8. Scan the QR code shown on screen.
9. Enter two consecutive codes from the app.
10. Click Add MFA.
11. MFA device is successfully added.
12. Logout and login again using:
13. Email + Password
14. MFA code from app

Result:



**MFA authentication is successfully enabled for the AWS account.**

💡 Extra Line (if you want to impress examiner)

MFA adds an extra layer of security by requiring a one-time code along with password.



>>>>>>>>>✍️ **ASSIGNMENT 3**

**Problem Statement:**

**Create an IAM user with full access to S3.**



Procedure:

1. Login to AWS Console (root user).
2. Search and open IAM service.
3. Go to Users → Add Users.
4. Enter user details:
5. Username
6. Enable AWS Management Console access
7. Select IAM user
8. Set custom password
9. Click Next.
10. Select Add user to group.
11. Click Create group.
12. Create group:
13. Enter group name
14. Search S3 in policies
15. Select required S3 full access policies
16. Click Create group
17. Select the created group → Click Next.
18. Review and click Create User.
19. Download login credentials (.csv).
20. Logout from root account.
21. Login as IAM user using:
22. Account ID
23. Username
24. Password
🔍 Verification:
25. Search S3 → Access granted ✔
26. Search EC2 → Access denied ❌

Result:



IAM user is successfully created with access only to S3.

Extra Line (for marks)

**IAM allows controlled access by assigning specific permissions to users.**



>>>>>>>**ASSIGNMENT 4**

**Problem Statement:**



**Create a private S3 bucket, upload a file, and access it using a pre-signed URL.**



Procedure:

1. Login to AWS Console (root user).
2. Search and open S3 service.
3. Click Create Bucket.
4. Configure bucket:
5. Enter unique bucket name (no spaces, no uppercase)
6. Select region (ap-south-1)
7. Keep Block all public access enabled
8. Keep default settings
9. Click Create Bucket.
10. Open the created bucket.
11. Click Upload → Add files → Upload.
12. Select uploaded file → Click on it.
13. Copy Object URL and open in browser.



👉 Access Denied (because bucket is private)



🔐 Generate Pre-Signed URL:

1. Go back → Select file.
2. Click Actions → Share with pre-signed URL.
3. Set expiry time → Create URL.
4. Paste URL in browser.



👉 File opens successfully ✔



Result:



The file is accessed securely using a pre-signed URL from a private bucket.



💡 Extra Line (for marks)

**Pre-signed URL provides temporary access to private objects without making the bucket public.**



>>>>>>>>**ASSIGNMENT 5 (SIMPLIFIED)**

**Problem Statement:**



**Create a public S3 bucket, upload a file, and verify access using object URL.**



Procedure:

1. Login to AWS Console (root user).
2. Search and open S3 service.
3. Click Create Bucket.
4. Configure bucket:
5. Enter unique bucket name
6. Select region (ap-south-1)
7. Enable ACLs (Bucket owner preferred)
❌ Uncheck Block all public access
✔ Acknowledge warning
8. Keep other settings default
9. Click Create Bucket.
Upload File:
10. Open the created bucket.
11. Click Upload → Add files → Upload.
🔍 Test Object URL:
12. Select file → Copy Object URL.
13. Open in browser.
👉 Access Denied (permission not given yet)
🔓 Give Public Permission:
14. Go to Permissions tab.
15. Click Edit (ACL).
16. Enable:
17. ✔ Read access for Everyone (public)
18. Save changes.
19. 🌐 Final Test:
20. Copy Object URL again.
21. Open in browser.



👉 File accessible successfully ✔



**Result:**

**The file is successfully accessed using public object URL.**

**💡** Extra Line (VERY IMPORTANT)

Public bucket requires both disabling block public access and setting object-level permissions.



>>>>>>>>**Ass6:-Upload a static website on S3**



>**Create three HTML file anywhere to your computer. (index.html, pre.html, next.html)**  



</body>

</html><!DOCTYPE html>

<html lang="en">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0">       \[Index]

&#x20;   <title>Document</title>

</head>

<body>

&#x20;   <a href="pre.html">go to previous page</a>

&#x20;   <a href="next.html">go to next page</a>

&#x20;   

</body>

</html>





<!DOCTYPE html>

<html lang="en">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0">   \[pre]

&#x20;   <title>Document</title>

</head>

<body>

&#x20;   <a href="index.html">go to next page</a>

</body>

</html>





<!DOCTYPE html>

<html lang="en">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0"> \[next]

&#x20;   <title>Document</title>

</head>

<body>

&#x20;   <a href="index.html"> go to index page</a>

</body>

</html>





Procedure:

1. Login to AWS Console (root user).
2. Create a public S3 bucket (refer Assignment 5).
3. 📁 Create HTML Files:
4. Create 3 HTML files in system:
5. Home.html
6. About.html
7. Next.html
8. 📤 Upload Files:
9. Open created S3 bucket.
10. Click Upload → Add files → Upload all HTML files.
11. 🔓 Make Files Public:
12. Select all files.
13. Click Actions → Make public using ACL.
14. ⚙️ Enable Static Website Hosting:
15. Go to Properties tab.
16. Scroll to Static website hosting.
17. Click Edit → Enable.
18. Set Index document = Home.html.
19. Save changes.
20. 🌐 Access Website:
21. Copy Bucket website endpoint URL.
22. Open in browser.
23. 
24. 👉 Website loads successfully ✔
25. 👉 Navigation between pages works ✔



Result:

**Static website is successfully hosted on Amazon S3.**



💡 Extra Line (VERY IMPORTANT)

S3 can host only static websites (HTML, CSS, JS), not dynamic applications.

🎯 Key Concept (VIVA)

👉 S3 acts as a web server for static content





>>>>>>>**Ass7:-Hosting a website on EC2.** 



Problem Statement:

Upload and host a static website on EC2.



Procedure:

1. 🖥️ Launch EC2 Instance:
2. Login to AWS → Open EC2.
3. Click Launch Instance.
4. Configure:
5. Name of instance
6. OS → Ubuntu
7. Create Key Pair (.pem)
8. Allow HTTP \& HTTPS traffic
9. Launch instance and wait until Running.
10. Copy Public IPv4 address.
11. 🔐 Connect to EC2:
12. Open SSH client (Bitvise/Terminal).
13. Enter:
14. Host → Public IP
15. Username → ubuntu
16. Use .pem key
17. 
18. 👉 Login to server
19. 
20. ⚙️ Install nginx:
21. Run commands:
22. **sudo apt-get update**
23. **sudo apt-get upgrade**
24. **sudo apt-get install nginx**
25. 📁 Upload Website Files:
26. Go to directory:
27. cd /var/www/html
28. Give permission:
29. sudo chmod 777 html
30. Upload HTML files (via SFTP/drag-drop).
31. 👉 Ensure main file is index.html
32. 🌐 Test Website:
33. Open browser → Enter Public IP



👉 Website loads successfully ✔



Result:

**Static website is successfully hosted on EC2 using nginx.**



💡 Extra Line (VERY IMPORTANT)

EC2 provides a virtual server, and nginx acts as a web server to host the website. 



&#x20;                                                                                                    

>>>>>>>>**Ass8:-Deploy a project from a local machine to GitHub and vice versa.** 

✍️ ASSIGNMENT 8 (MINIMIZED – FULL CONTENT PRESERVED)

Problem Statement:

Deploy a project from Local Machine to GitHub and vice-versa.



Procedure:

🔹 1. Install \& Setup

Install Git for Windows from https://gitforwindows.org/ and integrate with Windows shell.

Open https://github.com/ → Sign In / Sign Up.

🔹 2. Create Repository

Click “+” → New Repository.

Enter repository name.

Select Private.

Click Create Repository.

🔹 3. Generate Token (for authentication)

Go to Profile → Settings → Developer settings.

Select Personal Access Tokens → Tokens (classic).

Click Generate new token (classic).

Enter:

Token name

Expiry (e.g., 90 days)

Select required permissions

Click Generate Token → Copy \& save safely.

🔹 4. Open Repository Page

Go back to GitHub home → open your repository → keep Code section open.

🔹 5. Clone Project using Git Bash

Create a folder → Right click → Git Bash Here.

Run:

**git initgit clone https://github.com/sudip7407/New-Repo1.gitls -A**

Remove unwanted files:

**rm -r .git/cd New-Repo1/ls -Arm -r .git/rm -r .gitignorecd ..**

👉 Now project is cleaned and ready. 



🔹 6. Open Project Folder Again

Open folder → Right click → Git Bash Here.

🔹 7. Configure Git

Run:

**git initgit statusgit config --global user.email "your email"git config --global user.name "your username"git config user.namegit config user.email**

🔹 8. Add, Commit \& Push

Run:

**git add .git statusgit commit -m "your message"git remote add origin https://github.com/username/repo.gitgit push -u origin master**

Login using Token (not password).

🔹 9. Verify Upload

Refresh GitHub repo → files will appear.

🔹 10. Add Collaborators (Optional)

Go to Settings → Collaborators.

Add users using username/email.

Result:

Project is successfully cloned, modified, and uploaded to GitHub.



💡 Key Concepts (Viva)

git init → initialize repo

git clone → download repo

git add → stage files

git commit → save changes

git push → upload to GitHub



>>>>>>>**Ass9:-Deploy a project from GitHub to EC2.** 



>Go to GitHub Website https://github.com/ and Sign In to your account.

>Also, Sign-In to your AWS account.

>Create an EC2 instance (Refer to Ass7)

>Connect the to the instance using the Bitvise SSH Client (Refer to Ass7)

>Now Click on New Terminal Console option in the Left Sidebar of the Bitvise Client.

>A terminal window will open and in it type the following commands:-

\-> sudo apt-get update \&\&  sudo-get upgrade

(After few steps of progression, in case of any prompts asking (Y/N) press ‘y’ button and then press ‘Enter’ to continue. At the last stages if a UI appears on the screen, just press ‘Enter’ to continue. After the whole process is complete enter the next command as mentioned below)

\->sudo apt-get install nginx

(After few steps of progression, in case of any prompts asking (Y/N) press ‘y’ button and then press ‘Enter’ to continue. At the last stages if a UI appears on the screen, just press ‘Enter’ to continue. After the whole process is complete enter the next command as mentioned below)

\-> nginx -v

(This command displays the nginx version installed in the server system)

\-> curl -Sl https://deb.nodesource.com/setup\_18.x | sudo -E bash –

(This command downloads NodeJS files with all dependencies in our server system) sudo apt install nodejs(Press ‘Enter’ to continue when any UI appears on screen)(This command installs NodeJS in our server system)

(This command displays the version of NodeJS installed in our server system) Now, minimize the terminal window. Go to the browser where our GitHub is Logged-In.

7\. Go to your GitHub Repository which you want to upload in your EC2 server.

8\. Click on the code button (in green colour).

9\. Now copy the HTTPS address of your Repository

10\. Now return to the minimized terminal window and enter the following commands:- 

\->git clone https-address-you-just-copied-in-step-10

(Remember to paste your own https address that you copied in the above command in place of the one given in the screenshot)(As shown in the screenshot, you will be asked to enter your username for GitHub. So mention your username there. After that you will be requested to provide your password. However, you have to enter your Account Token you generated instead of your password. If you don’t have a Account Token then refer to Ass7 and create one for your GitHub account. Now copy-paste the Account Token (from the text file you haved saved it) where it wants to mention your password. For pasting just Right click for a single time on the terminal where you want to paste)(Note you won’t be able to see your pasted token on the terminal as it is hidden by default. So just press ‘Enter’ to continue)

\->dir

(As seen this is the name of our cloned repository. This means a new directory has been created in our present working directory which has been named automatically to match the name of our Repository.)

\->cd myRepoV1/(Now we enter into the directory)

\-> ls -A

(This command displays all the files in the current directory)(We observe that we have all the files that we have in our Repository has been cloned in our directory in the server system)

->npm install

Go back to your Repository in Github.

12\. Open your “index.js” file

13\. Check the port no. specified in the program. It is specified in the app.listen() method as the first parameter. Here it is ‘4000’. Copy or remember this no. as it is the port no. and will be required to connect to our website.

14\. Now go back to your AWS EC2 instances page.

15\. Click on the instance that is being used.

16\. Scroll down until you find a section bar where by default the details option is selected. Select the Security option. It is beside the Details option (in blue).

17\. Then click on the security groups link under security groups

Then click on Edit Inbound Rules button.

19\. Click on the Add Rule button.

20\. A new Row will be generated. Let the type remain Custom TCP. Under Port Range write your Port no. you want to open. In this case we have 4000 port no.  Next in source click on the search box and the first option with value 0.0.0.0/0 should be selected.

21\. Now click on the save rules button.We have successfully added the Port No. to our Inbound rules. Now we can access the our website. But first we need to start our server.

22\. We return back to the terminal and type:- node index.Our server has started and it is also reflected by the terminal prompt. Now to check we need to open another browser and type in the IPv4 address of our EC2 server to access our website.

23\. Now copy the IPv4 address of your EC2 server and paste it in another browser. But before pressing Enter add a colon (:) and then mention the Port No. mentioned in the index.js file. For our case it is 4000. In our case the full address resulted in the one in the below screenshot.

&#x20;

24\. Now press Enter to load the website.

25\. We have successfully deployed our project from GitHub to our EC2 server. Now if we want to change something in our project or file or code we will follow these general steps:

26\. Suppose we want to modify the displayed message. So open the index.js file in GitHub.

&#x20;27. After opening we click on the pen icon on the right corner side of the code viewer.

28\. We then modiify the string passed through the res.send() method.

29\. Now after editing, scroll-down and click the Commit changes button.

30\. Our changes have finally been commited in our Repository in GitHub.However our changes have not been reflected in our Remote Server. For that we have to ‘pull’ the new updated files into the repository directory in our Remote Server.

31\. We have to Close our already running Server. For this, go to the Terminal which we have been working with. Then press <CTRL + C> shortcut to close the server.Our server has been stopped.

&#x20;

32\. Now type:- git pull(Enter the username when asked)(Enter your account Token as your Password when asked for password)(Right click once to paste, then press Enter)Now we have to restart the server. node index.js

33\. We now have to Refresh our browser where we have our website open.The changes have been successfully reflected. This is how we have to edit and update our project if required.We have successfully completed our task of Deploying our project from GitHub to our EC2 server.







>>>>>**Ass10:-Deploy a project from GitHub to EC2 by creating a new security group and user data.** 







1.sign in to your AWS account.

2.Go to your EC2 dashboard.

3.Scroll down and click on security group option on the left side nav bar under network \& security option.

&#x20;

4.Select all the security groups other than the one named “default”.

5.Then click on Action button.

6\. Scroll-Down the dropdown list until you find the “delete all security groups” option.

7\. Now only the “default” security group remains and we keep it that way.

8\. Now click on the “Create Security Group” button.

9\. Now start by giving a name to the security group and giving its description (anything).Let the VPC remain unchanged.

&#x20;

10\. Next, we will add Inbound Rules. Start adding by clicking the Add rule button.

a)SSH

B)HTTP

C)HTTPS

D)CUSTOM TCP

&#x20;

The last one with custom TCP has a specific port range that we require to connect to our project. It has been specified in our index.js file (refer Ass9).Now the final Inbound Rules section should look like this.

11\. Next outbound rules and all other sections remain unchanged. Now Click on the create security group button.

12\. Now go back to the security groups list and click on the security group ID of the newly created Security Group.

After clicking we can view the inbound rules that we added during its creation.

&#x20;

13\. Now we go to the instances section from the left side nav bar.

14\. Now we Create a new EC2 instance. Click on the Launch Instance button.

Now, a) Give the name. b) Select Ubuntu as OS. c) Select a keypair or generate a new one if none is available. d) Then under Network settings select the Select Existing Security Group option. E) now under the security groups dropdown menu select the one we just created.

f) Now scroll down and click on the Advanced Details option.

g) Now again scroll-down to the newly appeared sub-sections until you find User Data section.

h) Write the following commands in the given box. Remember this user data is given to execute the given commands once the server starts. So essentially, we can provide all commands that we entered in our Assignment 9 previously and execute them without connecting to our server itself!! They will be executed sequentially.

&#x20;

Now, here is a caveat. We have created a private repository in GitHub. So, whenever we run the git clone command it asks for our username and password. Hence this cannot be executed directly through our User Data instructions. We have to connect manually and enter all commands starting from the git clone command.

i)	Now we click on the launch instance button.

15\. Now we Click on the ‘Instance Id’ link of our newly created server in our Instances list.

16\. Now click on the connect button.

&#x20;17. Again, click on the connect button.

18\. After this anew Tab will open with a Bash Terminal that is of our remote EC2 server!Here we can type all our required commands that we used to type in a similar terminal by connecting to our remote server through our Bitvise SSH client software in our previous assignments.

19\. Now type the following commands in the terminal:-

\->git clone https://github.com/.......................................... //Your GitHub Repository URL

Give your Username of GitHub when asked.

Give your account Token when your Password is asked.

\-> cd YourRepositoryname/

\-> npm install node index.js

20\. Now copy and paste the Public IPv4 address of your EC2 .



21\. Now append the port no. 4000 (for our case) to the IP address in the browser with a “:” sign.



We have successfully Deployed a project from GitHub to EC2 by creating a new Security group and User Data.





>>>>>**Ass11:-Build scaling plans in AWS that balance the load on different EC2 instances.** 





1\. Sign-in to GitHub. Make sure the Repository which will be cloned is made public or not.

a. For This, select the “settings” tab of your repository.

b. Next Scroll Down until you reach the danger-zone section.

&#x20;

c. In here, check The Change Repository visibility option. Here, we can see the repository is currently Public. If it shows Private then click on the Change Visibility option and follow the on-screen Instructions to make the repository Public.

2\. Now in another tab open AWS and Sign-in to your console.

3\. Now go to your EC2 dashboard.

4\. From the Left Side Nav-bar Go to your Instances Section. Under it Click the launch templates button.

5\. Now click on the Create Launch Templates button.

6\. Now, give a name and description for your EC2 template you are about to create. Here we gave the same for both the fields. Next, Check the “Provide Guidance” box.

7\. Next, under the quick start menu select Ubuntu as the OS. 

8\. Under Instance type select t2. micro type of configuration.

9\. Select Existing Key-Pair and Security Group and if not applicable then Generate or Create a Key-Pair or Security Group wherever required 

10\. Now, Click on the Advanced Group Section at the bottom. Scroll Down to User Data Section and paste the following commands in the provided box. 

After adding the commands, it will look like this………

11\. Now click on the Create Launch Template button.

12\. Now from the Left side Nav Bar go to Auto Scaling Groups under Auto-Scaling section.

13\. Now click on Create Auto Scaling Group.

14\. Now, Give a unique name to your new Auto Scaling Group. Also select the Launch Template that we recently created by using the drop-down menu under Launch Templates section.

15\. Under the selected Launch Template click on the version option and select Latest.

16\. Now click on the Next button.

17\. After that, Under Availability Zones and Subnets select all the zones that appear.

18\. Again, click on the Next button.

19\. Now Under Load Balancers select the Attach to a New Load balancer option.

20\. Now select Internet-Facing under Load balancer scheme.

21\. Under Listeners and Routing enter the port no. of the project and select Create target group followed by giving the target group a name.

22\. Now click on the next button.

23\. After clicking on the Next button, a new page will open. Under Group Size mention:

&#x20;a) Desired Capacity = 2

b) Minimum Capacity = 2 

c) Maximum Capacity = 3

24\. Now under Scaling policies Choose the Target Tracking Scaling policy option.

Select the metric type as Average CPU utilization.Set Target Value to 50.Set Warm-Up time to 300 seconds under Instances Need.

25\. Then click on next.

26\. Nothing to do in Notifications page. So again, click on the Next button.

27\. No tags needed. Again, click on the Next button.

28\. Now Review your Auto-Scaling Group you are going to create. Now click on the Create Auto-Scaling Group button.

29\. Now we can go to the Auto Scaling Groups section and find our newly created Auto Scaling Group.

&#x20;

30\. Return to the Instances Page using the Left side Nav bar.

31\. Click on the First instance. Copy its public IPV4 DNS.

&#x20;

32\. Paste it in another browser.

We can successfully access the webpage 

33\. Now to access our project webpage we need to append the port no. (4000) of our project with a “:”

34\. To test our Auto-Scaling Group actually works we need to crash or overload the existing instance servers.

Then only our Auto-Scaling Group will provide fresh instance servers automatically in case of crash; or it can provide extra servers to handle overloads.

35\. We will now CRASH THE SERVER INSTANCES by terminating them.

36\. Go to the instances page. Select the server instances.

37\. Now click on the Instance State button up top. From the drop-down select the Terminate instance option.

38\. Refresh the instances the page from time to time. After few seconds the instances will get terminated.

39\. Wait for some time. Keep refreshing using the refresh button on the left side of Instance state button. 

40\. After some you will notice a new instance server will appear automatically! To help finding it more easily we need to activate the instance running filter. Click on the search box below the Instances Section Heading. 

Start typing running.

Select the option “Instance state = running option in the suggestion dropdown. The filter will be activated. You can alternatively type the command directly in the search-box directly. Now, only the running instances will be shown in the list.



41\. After some few seconds of refreshing we will be able to see two new servers are running.

&#x20;Now again copy paste the new public IPv4 DNS of the first instance and port no. in the other browser to see if the instances are working. It will be working.So, our Auto-Scaling Group can handle instance crashing by providing new fresh instances.

42\. We will now OVERLOAD THE SERVER INSTANCES by running scripts and increasing CPU utilization value above the threshold that we specified during Configuration of the Auto scaling group.

43\. For it we will use:

a) Use Bitvise SSH client for instance 1.

b) Use direct connect terminal in AWS for instance 2.

44\. For Instance-1:

a) Copy the public IPv4 address

b) Open Bitvise SSH client.

c) Paste the IP and select/specify the necessary options. (Refer Ass7)

d) Now Log-In to your server.

e) Open the new Terminal.

f) Now enter the command:  nano infil.sh

g) After the command a new nano Editor window will open. Type the following in it.

\#!/bin/bash

while true

do 

&#x20;      echo “Loop running”

done

h) Now, to save and close the shell script we need to press the following shortcuts and keys sequentially:

Ctrl+X

Y

Enter

i) Now you will be returned back to the terminal.

j) Now type the following commands: -> chmod +x infil.sh (Used to give the execute permission for the infil.sh file)  ->./infil.sh(Used to execute the infil.sh script)

k) Now the script will start running infinitely!

l) DO NOT CLOSE THE TERMINAL. Keep it minimized.

45\. For Instance-2:

a) Click on the instance 2.

b) Now click on the connect button 

&#x20;

c) Click on connect again

d) After the terminal gets opened we again follow the same steps as we did for instance-2

e) Enter the command:  nano infil.sh

f) After the command a new nano Editor window will open. Type the following in it.

\#!/bin/bash

while true

do 

&#x20;      echo “Loop running”

done 

g) Now, to save and close the shell script we need to press the following shortcuts and keys:

h) Now 

Ctrl+X

Y

Enter

h)you will be returned back to the terminal.

i) Now type the following commands:

\-> chmod +x  infil.sh (Used to give the execute permission for the infil.sh file)

\-> ./infil.sh(Used to execute the infil.sh script)

j) Now the script will start running infinitely!

k) DO NOT CLOSE THE TERMINAL TAB. Go back to the previous tab to keep working in AWS.46. Now go to the instances page.47. Select both the instances.

48\. Click on the instances white bar at the bottom of the page.

49\. Now drag the two bars to expand the view.

50\. We are interested only in the CPU utilization graph. Click on the maximize icon by hovering over the graph as shown in the fig to maximize this graph.

&#x20;

51\. Our 1st instance has already crossed over 50% utilization. That’s why we can see already a new third instance has been initiated by our auto-scaling group to compensate for the overload.

&#x20;

52\. There can only be 3 servers running at a time for us as specified in our Auto-Scaling group when we were creating it. Hence, we have reached our maximum limit of instances running concurrently. 

Hence, our Auto-Scaling Group can handle instance overloading by providing new instances to handle the overloading.Note that our project webpage was not at all disconnected because of this.

We have successfully created, configured and tested our Auto-Scaling Group.







>>>>>**Ass12:-: Deploy a project from Github to EC2 without using Port**.



1\. Sign-in to AWS console.

2\. Go to the EC2 dashboard. Now go to the instances page.

3\. Click on the create new instance button.

4\. Now create an EC2 server using the Security Group created earlier and enter the user data(Refer to Ass10)

&#x20;

5\. Create the instance and click on the instance after creation.

6\. Copy the public IPv4 address and paste it in another browse. The nginx homepage will show up.

&#x20;

Our server is working perfectly. Note, in previous assignments we used to connect to our project webpages using port no. However, in this exercise we are going to access our project webpage without using any port no.

7\. Copy the Public IPv4 address of the server instance and use this to connect it to the server using Bitvise SSH client. (Refer Ass7)

8\. Now open the terminal in Bitvise.

9\. Enter the following commands in it.

\-> pwd

(To check current directory)

\-> cd /

(To go to root folder)

\-> pwd

\-> cd /etc/nginx/sites-available/

(To open the sites-available directory under nginx)

\-> sudo nano default

10\. After opening the default file in the nano editor, search for the location / {}. It should be after server\_name\_;

11\. Comment out the location block and each and every line inside the block.

Server\_name\_;

Location / {

12\. Now paste the following code just under the closing curly bracket.

location / {

proxy\_pass http://localhost:4000;

proxy\_http\_version 1.1;

proxy\_set\_header Upgrade $http\_upgrade;

proxy\_set\_header Connection 'Upgrade';

proxy\_set\_header Host $host;

proxy\_cache\_bypass $http\_upgrade;

}	

&#x20;

13\. Now save it by Ctrl+X and exit nano editor.

14\. You will be reverted back to the terminal. Type the following command…..

\-> sudo systemctl restart nginx

15\. Now paste the public IPv4 address in your browser. Now press Enter. Our project page will show up without entering our port no.

We have successfully deployed a projet





>>>>>✍️ **ASSIGNMENT 13**

**Problem Statement:**



**Create a WorkMail for your profile.**



Procedure:

1. 🔹 1. Open WorkMail
2. Login to AWS Console.
3. Change region to N. Virginia.
4. Search WorkMail → Open service.
5. 🔹 2. Create Organization
6. Click Create Organization.
7. Select Free test domain.
8. Enter unique organization name/alias.
9. Click Create Organization.
10. Wait \~2 minutes until status becomes active.
11. 🔹 3. Create User
12. Open organization → Go to Users.
13. Click Create User.
14. Enter:
15. Username
16. Display name
17. Password
18. Click Create User.
19. 🔹 4. Access WorkMail
20. Return to organization page.
21. Click WorkMail web application link.
22. Login using created user credentials.
23. 🔹 5. Test Email Service
24. Click New Email → Send mail to your Gmail.
25. Check Gmail → Mail received ✔
26. Reply from Gmail to WorkMail.
27. Check WorkMail inbox → Mail received ✔

Result:



**WorkMail organization and user are successfully created and email service is working properly.**



💡 Key Concepts (Viva)

WorkMail → AWS email service

Organization → group of users

User → individual email account



>>>>>**Ass14:-Create an elastic IP for an instance.**

1\. Sign-in to your AWS console.

2\. Create an EC2 instance. (We do not need any user-data or any custom security group for this assignment)

3\. After the instance gets created click on it. Copy the public IPv4 address and paste it in a simple text file anywhere in your pc.

&#x20;

4\. Now go back to the instances list and select our instance.

5\. After selection click on the Instance state button and click on the Stop Instance option.

6\. Wait for few seconds. 

7\. Now again select the instance and click on the Instance state button. Now click on the start instance button.

8\. Click on the instance and copy the IPv4 address again and paste it in the same text file.

9\. Now compare both the new and old IP address and notice that they are not the same.

So even if we stop and restart our same instance it changes it public IPv4 address. This may not be desirable in some situations. So, to ensure that our instance does not change its public IPv4 address under any circumstances, we need to create an Elastic IP and associate/bind the instance to it. After that it will always be assigned the same Elastic IPas its public IPv4 address (static) all the time.

10\. For creating an Elastic IP, we need to go scroll down the left side Nav bar and find the Network and security section.

11\. Under it click on the Elastic IPs option.

&#x20;

12\. Now, click on the Allocate Elastic IP address button on the right side. No need to change any options. Just click on the Allocate button.

13\. Now click on the Elastic IP address (in blue).

14\. Next click on the Associate Elastic IP address button.

15\. Choose your instance you want to associate with it.

16\. Keep the Private IP address as specified in the dropdown when clicking for the Private Address.

17\. Select the Allow Elastic IP to be reassociated option if we want to reuse it again for another instance.

&#x20;

18\. Now click the associate button.

19\. The Elastic IP should have been successfully associated with the instance.

20\. To check it go back to the instances page. Click on the Instance and see the Public IPv4 address and the Elastic IP address. They should be same. Also notice that the public IPv4 address has turned into a hyperlink to the Elastic IP page.



Now stop and restart the instance and see if the public IPv4 address changes or not. It will not change.

Hence, we have successfully created an Elastic IP for an instance.

To delete the Elastic IP, follow these steps:1. Click on the Elastic IP.2. Click on the actions button.

1\.	Click on the Elastic IP.

2\.	Click on the actions button.



3\.	From the drop-down menu select Disassociate Elastic IP address. Then again click on disassociate on the pop-up.

&#x20;        4. Next again click on the Actions button and this time select Release Elastic IP address.

5\. Now you can go back to your instance and see that the IPv4 address has already changed to a random one and it has no Elastic IP address associated with it. Now you can terminate the instance.







>>>>>**Ass15:-Create a serverless computing service.**



1\. Sign-in to your AWS console.

2\. Search for Lambda Click on the first result named Lambda.

&#x20;

3\. Now click on the Create Function button on the top right corner.

4\. Select Author from scratch option.

5\. Give the name of the function.

6\. Choose Node.js as the Runtime. (No need to change architecture.)

7\. Now click on the create function button.

8\. Now scroll-down to the code section of your newly created function.

9\. Change the string in the code to be displayed.

&#x20;

&#x20;We changed it to this………

10\. Now go to File option and click on save to save the changes.



11\. Now click on the Test button.

12\. Select Create New Event. Then give a name. Then click on save.

13\. After saving. Now click on the Deploy button.

14\. After successful deployment a message will pop as mentioned below and the deploy button will be locked out, indicating that our Function has been successfully deployed.

15\. Now go to the configuration tab.

16\. Click on the Function URL option in the left side Bar.

17\. Click on Create function URL.

18\. Choose NONE and click on the save button.

19\. Now copy the newly created Function URL and paste it in a different browser.

&#x20;

We have successfully Created a Serverless Computing service.

To delete the Lambda Function, follow these steps:

1\.	Click on the Actions button on the top right side.

&#x20;       2.Select the Delete function option and then click on delete button in the pop-up.











**sudo apt-get update**

**sudo apt-get upgrade**

**sudo apt-get install nginx**

**curl -SL https://deb.nodesource.com/setup\_16.x|sudo -E bash -**

**sudo apt install nodejs**

**nodejs -v**

**git clone http://github.com/sudip7407/Repo1.git**

**cd Repo1**

**npm install**

**node index.js**

&#x20;                                                

