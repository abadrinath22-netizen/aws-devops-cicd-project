# Automated CI/CD Pipeline for Cloud Application Deployment Using Jenkins, Docker and AWS

A beginner-friendly DevOps project that automates the build, testing,
containerization, and deployment of a Python Flask web application on an
AWS EC2 Ubuntu server.

Whenever code is pushed to the configured GitHub repository, a GitHub
webhook notifies Jenkins. Jenkins checks out the latest code, runs basic
validation and unit tests, builds a Docker image, and replaces the
running application container. Nginx acts as a reverse proxy so users
can access the application over HTTP.

## Project architecture

``` text
Developer
   |
   | git push
   v
GitHub repository
   |
   | Push webhook
   v
Jenkins on AWS EC2
   |
   |-- Checkout source code
   |-- Build / syntax validation
   |-- Run unit tests
   |-- Build Docker image
   |-- Deploy Docker container
   v
Dockerized Flask application (127.0.0.1:5000)
   ^
   | reverse proxy
Nginx (port 80)
   |
   v
User's web browser
```

## Technologies used

-   **AWS EC2** --- cloud virtual machine
-   **Ubuntu Server 24.04 LTS** --- operating system
-   **Jenkins LTS** --- CI/CD automation server
-   **Java 21** --- Jenkins runtime
-   **Git and GitHub** --- source-code version control and hosting
-   **GitHub webhook** --- triggers Jenkins after a push
-   **Docker Engine** --- builds and runs the application container
-   **Python 3 and Flask** --- web application
-   **Nginx** --- reverse proxy
-   **Python unittest** --- basic automated tests

## Repository structure

``` text
aws-devops-cicd/
â”œâ”€â”€ app.py
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ Dockerfile
â”œâ”€â”€ test_app.py
â””â”€â”€ Jenkinsfile
```

## Application endpoints

  Endpoint    Purpose
  ----------- -----------------------------------
  `/`         Displays the application homepage
  `/health`   Returns a simple health status

The Flask application listens on port `5000` inside the container.
Docker publishes it only on the EC2 loopback interface
(`127.0.0.1:5000`), and Nginx forwards public HTTP traffic from port
`80` to that local port.

## Prerequisites

1.  An AWS account with permission to create and manage EC2 resources.
2.  A GitHub account and a repository for this project.
3.  VS Code or another editor.
4.  Basic knowledge of Linux terminal commands and Git.
5.  An SSH key pair for connecting to the EC2 instance.

### Suggested EC2 configuration

  -----------------------------------------------------------------------
  Setting                             Suggested value
  ----------------------------------- -----------------------------------
  AMI                                 Ubuntu Server 24.04 LTS

  Instance type                       `t3.medium` preferred for Jenkins +
                                      Docker on one host

  Storage                             20--30 GiB

  Key pair                            RSA `.pem`

  Security group                      SSH (22) restricted to your IP;
                                      HTTP (80) as needed; Jenkins (8080)
                                      restricted to administrator IP
  -----------------------------------------------------------------------

Instance pricing and free-tier eligibility vary by AWS account, region,
and date. Check the EC2 pricing shown in your AWS console before
launching.

> **Learning environment note:** This project places Jenkins and the
> application on one EC2 instance to keep the demonstration simple. A
> production environment should normally separate CI infrastructure from
> application servers and use a secured HTTPS endpoint for Jenkins.

## Setup overview

### 1. Launch and connect to EC2

Launch an Ubuntu 24.04 EC2 instance, download its `.pem` key, and
connect:

``` bash
chmod 400 jenkins-key.pem
ssh -i jenkins-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace `YOUR_EC2_PUBLIC_IP` with the instance's public IPv4 address.

### 2. Update Ubuntu and install basic tools

``` bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl wget unzip nano python3 python3-venv python3-pip
```

### 3. Install Java 21

``` bash
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

### 4. Install Jenkins LTS

Follow the current official Ubuntu installation instructions:
<https://www.jenkins.io/doc/book/installing/linux/>

After installation:

``` bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Retrieve the initial administrator password:

``` bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open `http://YOUR_EC2_PUBLIC_IP:8080` from an administrator-approved
network, unlock Jenkins, install suggested plugins, and create an
administrator account.

### 5. Install Docker Engine

Follow the official Docker Engine for Ubuntu instructions:
<https://docs.docker.com/engine/install/ubuntu/>

Verify Docker:

``` bash
sudo docker --version
sudo docker run hello-world
```

Allow the Jenkins service account to use Docker:

``` bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins docker ps
```

Docker group membership grants powerful, effectively root-level access
to the host. Only do this on a trusted learning server and protect
Jenkins access.

### 6. Install Nginx

``` bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

### 7. Create and test the Flask application

Create the project files listed above. Install Flask in a local virtual
environment when testing on your development computer:

``` bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m unittest -v
python app.py
```

Open `http://127.0.0.1:5000` locally to view the application. Stop it
with `Ctrl+C`.

### 8. Push the project to GitHub

Create a GitHub repository, then run these commands in the project
directory:

``` bash
git init
git add .
git commit -m "Initial CI/CD project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/aws-devops-cicd.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username. If Git is already
initialized or a remote already exists, do not repeat those
initialization commands; check with `git remote -v`.

### 9. Configure the Jenkins pipeline job

In Jenkins:

1.  Select **New Item**.
2.  Enter `AWS-DevOps-CI-CD`.
3.  Select **Pipeline**, then click **OK**.
4.  Under **Build Triggers**, enable **GitHub hook trigger for GITScm
    polling**.
5.  Under **Pipeline**, choose **Pipeline script from SCM**.
6.  Select **Git** as SCM.
7.  Enter the repository URL:
    `https://github.com/YOUR_USERNAME/aws-devops-cicd.git`.
8.  Set the branch to `*/main`.
9.  Set Script Path to `Jenkinsfile`.
10. Save the job.

For a private repository, configure a GitHub credential with the minimum
required repository read permission.

Install the Git, GitHub, and Pipeline plugins if they are not already
installed.

### 10. Configure GitHub webhook

In the GitHub repository, open **Settings â†’ Webhooks â†’ Add webhook**.

-   Payload URL: `http://YOUR_EC2_PUBLIC_IP:8080/github-webhook/`
-   Content type: `application/json`
-   Events: **Just the push event**
-   Active: enabled

GitHub must be able to reach the Jenkins endpoint. Do not leave Jenkins
exposed to the public internet over plain HTTP. For a real deployment,
configure HTTPS, restrict access, and use a secure webhook endpoint. If
temporarily opening port 8080 for a learning test, restrict it as much
as possible and remove the public rule after testing.

### 11. Configure Nginx reverse proxy

Edit the default Nginx site:

``` bash
sudo nano /etc/nginx/sites-available/default
```

Use this server block:

``` nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Test and reload Nginx:

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

### 12. Run and verify the pipeline

Click **Build Now** in the Jenkins job. Open the latest build and select
**Console Output**.

Expected pipeline stages:

1.  Checkout
2.  Build
3.  Testing
4.  Docker Build
5.  Deploy

After a successful build, verify the container on EC2:

``` bash
sudo docker ps
sudo docker images
sudo docker logs cloud-app-container
```

Open the application:

``` text
http://YOUR_EC2_PUBLIC_IP/
http://YOUR_EC2_PUBLIC_IP/health
```

### 13. Test automatic deployment

1.  Edit the homepage text or application version in `app.py`.
2.  Commit and push the change:

``` bash
git add .
git commit -m "Update application"
git push
```

3.  Check that GitHub records a successful webhook delivery.
4.  Check Jenkins for a newly triggered build.
5.  Confirm that all pipeline stages pass.
6.  Refresh the application in the browser and verify the updated
    content.

## Jenkins pipeline stages

  -----------------------------------------------------------------------
  Stage                               Description
  ----------------------------------- -----------------------------------
  Checkout                            Checks out the configured GitHub
                                      repository and branch

  Build                               Checks Python syntax and required
                                      project files

  Testing                             Runs Python unit tests

  Docker Build                        Builds a Docker image tagged with
                                      the Jenkins build number

  Deploy                              Removes the previous container and
                                      starts the new image
  -----------------------------------------------------------------------

## Useful troubleshooting commands

``` bash
# Jenkins status and logs
sudo systemctl status jenkins
sudo journalctl -u jenkins -f

# Docker status, containers, images and application logs
sudo systemctl status docker
sudo docker ps -a
sudo docker images
sudo docker logs cloud-app-container

# Nginx status and configuration test
sudo systemctl status nginx
sudo nginx -t

# Check application locally on the EC2 host
curl http://127.0.0.1:5000/health
curl http://127.0.0.1/health
```

Common issues:

-   **Jenkins page unavailable:** Check Jenkins service status and the
    EC2 security group.
-   **Git checkout fails:** Verify the repository URL, branch, and
    credentials.
-   **Docker permission denied:** Check Jenkins group membership and
    restart Jenkins after changing it.
-   **Tests fail because Flask is missing:** Ensure Flask is installed
    in the Python environment used by the Jenkins job. For a simple
    Ubuntu learning host, install the Ubuntu Flask package with
    `sudo apt install -y python3-flask`, or update the pipeline to
    create and use a Python virtual environment.
-   **Application unavailable:** Check the container logs, port mapping,
    Nginx configuration, and EC2 HTTP rule.
-   **Webhook does not trigger:** Check the GitHub webhook delivery
    status, Jenkins trigger setting, and network reachability.

## Security considerations

-   Never commit `.pem` files, AWS access keys, passwords, tokens, or
    Jenkins secrets.
-   Restrict SSH (port 22) to your own IP address.
-   Do not expose Jenkins publicly over plain HTTP for ongoing use.
-   Use HTTPS and strong authentication for Jenkins in any shared or
    production environment.
-   Treat Docker group access as privileged host access.
-   Keep Ubuntu, Jenkins, Docker, and application dependencies updated.
-   Do not store production secrets in source code or in the repository.
-   Review AWS costs and delete unused resources.

## Cleanup to avoid unnecessary AWS charges

When you have finished experimenting:

1.  Stop or terminate the EC2 instance if you no longer need it.
2.  Delete unused EBS volumes and snapshots if appropriate.
3.  Remove unused Elastic IP addresses and other billable resources.
4.  Check the AWS Billing console for ongoing charges.

Stopping an instance does not necessarily stop all storage or other
associated charges. Review the resources in your AWS account.

## Learning outcomes

After completing this project, you should be able to:

-   Launch and administer an Ubuntu EC2 instance.
-   Install and manage Jenkins, Docker, and Nginx.
-   Use Git and GitHub for source-code management.
-   Configure a Jenkins pipeline using a Jenkinsfile.
-   Trigger builds through GitHub webhooks.
-   Run basic automated tests.
-   Build and deploy Docker containers.
-   Configure Nginx as a reverse proxy.
-   Troubleshoot a basic CI/CD deployment workflow.

## Author

Name:Badrinath A.

------------------------------------------------------------------------

**Project:** Automated CI/CD Pipeline for Cloud Application Deployment
Using Jenkins, Docker and AWS\
**Status:** Learning / portfolio project