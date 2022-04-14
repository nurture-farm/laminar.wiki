## This guide helps you to configure the required file for the deployment of your microservice

## Deploying on AWS ECR with Docker

### What you need
- 5 minutes
- Your favourite IDE
- Follow this [guide](/nurture-farm/laminar-web/wiki/Required-Dependencies) to make sure you have all the required dependencies
- Follow this [guide](/nurture-farm/laminar-web/wiki/Quickstart-Guide) to generate a service from Laminar if you have not done that yet

### Look for a file named `build_and_publish.sh` under your service directory
![image](https://user-images.githubusercontent.com/67927586/163363558-6741f3df-2c11-4379-bbbc-10d5e26ff2ef.png)

### Things you need to configure in this file
#### 1. Change the `ECR link` to your own link
![image](https://user-images.githubusercontent.com/67927586/163363576-66ecf7cb-2de4-440d-8fa4-7ad6e0b616db.png)

#### 2. Change `DOCKER_IMAGE_TAG` to whatever tag you want it to be
![image](https://user-images.githubusercontent.com/67927586/163363591-d73dbd15-03d0-4e62-81f3-dc2f43f8d1b1.png)
#### 3. Pushing to ECR
Change TAG to your own tag and run the below command in the terminal of your service to push the image to your ECR. 
```
sh build_and_publish.sh TAG 
```
