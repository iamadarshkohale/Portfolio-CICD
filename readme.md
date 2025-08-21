# Portfolio-Jenkins-CICD

## Introduction:

The Portfolio-Jenkins-CI/CD project demonstrates how to set up an automated CI/CD pipeline for a personal portfolio website using Jenkins. Every code change pushed to GitHub triggers the Jenkins pipeline, which pulls the latest updates, builds the project, and deploys it seamlessly to the hosting environment (e.g., AWS EC2, S3, or Docker).

## Prerequisites:

Git & GitHub – Source code repository for the portfolio.

Jenkins – Installed and running with pipeline plugins enabled.

Java (JDK 11 or above) – Required for Jenkins.

Node.js / Python / Static HTML – Depending on your portfolio stack.

Web Server (e.g., Nginx/Apache) – To host the portfolio site.

AWS EC2 / S3 / Docker – Deployment environment.

## Step-by-step guide:

Step-1:Create Server

Login to AWS management console and launch a new instance named "Portfolio-server"

![img](./img/portfolio-server.png)

Step-2:Job creation

- Login to jenkins app and create a new job called "portfolio-deployment-job"

- Install plugins -> ssh agent,github,pipeline

- Checkin to git hook box- for webhook i.e automated pipeline.

![img](./img/Screenshot%202025-08-17%20170243.png)

Step-3:Clone repo

- Clone the github repo to local machine and open it in vscode.

![img](./img/Screenshot%202025-08-17%20170352.png)

Step-4:Add jenkins file

- Update the file using the code.

     - Add ssh credentials (can use same credentials of nodeapp)
     - Add deployment server public ip
     - Add github repo url (portfolio-repo)

- Commit the changes and push he changes and file to remote repo

jenkinsfile:https://github.com/iamadarshkohale/Portfolio.git

Step-5:Configuiring portfolio-server 

We have to manually install webserver because portfolio runs on port 80.It does not have seperate port number.

          - sudo apt update
          - sudo apt install apache2 -y
          - sudo systemctl start apache2
          - sudo systemctl enable apache2
          - sudo chown ubuntu:ubuntu /var/www/html/
          
We have to give permissions to ubuntu of user and group as ubuntu will create job in /var/www/html/



Step-6:Job configure

- Go back to jenkins server and configure the job.

     - Add github repo by selecting Pipeline SCM option
     - Update the jenkinsfile name i.e Jenkins->jenkins
     - Save the job

     ![img](./img/Screenshot%202025-08-17%20170551.png)

Step-7:Build

Click build now

Step-8:Webhook Creation

![img](./img/Screenshot%202025-08-17%20221228.png)

- Go to github repo to config webhook

   - Go to repo settings and select webhook

  - Create webhook
  - Payload URL- http://"jenkins-server-
    public-ip":8080/github-webhook/
  - Modify default file and again commit changes , push changes to remote repo and refresh the jenkins server ->new build successful appears which means the pipeline is set for automation for every changes made

![img](./img/Screenshot%202025-08-17%20170743.png)

## Summary:

The Portfolio-Jenkins-CI/CD project automates the process of building and deploying a portfolio website. With each commit to the GitHub repository, Jenkins automatically:

Fetches the latest code.

Runs build and test stages.

Deploys the portfolio to the hosting server/cloud.

This ensures the portfolio is always up-to-date, reliable, and production-ready, while showcasing DevOps skills with Jenkins-based automation.