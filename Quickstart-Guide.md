# Building a Microservice with Laminar
## This guide provides a sampling of how Laminar helps you accelerate Microservice development.

### What You Will build 
You will build a simple Microservice with Laminar using your MySQL queries. The generated service will be using GoLang and MySQL.

Your service will contain these APIs with the following details

| Title | SQL statement | SQL Parameters |  Mutation |
| ------ | ------ | ------ | ------ |
| FindAge | SELECT age FROM User WHERE id = ?; | id:User.id | S |
| UpdateAge | UPDATE User SET age = ? WHERE id = ?; | age:User.age,id:User.id | U |
| DeleteById | DELETE FROM User WHERE id = ?; | id:User.id | D |
| InsertValues | INSERT INTO User(id,age) VALUES(?,?); | id:User.id,age:User.age | I |

### What You Need
Please download the following files. You can open them in a code editor like VSCode and have a look before we begin the tutorial. To understand these files in-depth check this [guide](/nurture-farm/laminar-web/wiki/Example-input-files-with-explanation).

1. [Application.lam](https://drive.google.com/file/d/1zIf6LST9-A5eSGycksrjCsMdTl2dB5-z/view?usp=sharing)
2. [Dump.sql](https://drive.google.com/file/d/1V04mVO67qNn6mugMD8K7tVwcQtsqfkW2/view?usp=sharing)
3. [Config.json](https://drive.google.com/file/d/19EgyTi7JKbM6aJAITdQ1TpYaFSL26PIW/view?usp=sharing)

To download and install the required dependencies follow this [guide](/nurture-farm/laminar-web/wiki/Required-Dependencies).

### Uploading your files
Follow this [guide](/nurture-farm/laminar-web/wiki/How-to-Run-Laminar-in-Local) to run Laminar in your local.
![image](https://user-images.githubusercontent.com/67927586/163378814-ce6da306-c694-452a-b18f-c43be8604091.png)

### Download, extract your Microservice.zip
After clicking the upload button, if all your files are correct then a zip file would be downloaded like shown below
![image](https://user-images.githubusercontent.com/67927586/163378852-58cfbb2f-5d06-4e9c-84b8-c52efb6d4a76.png)


## After extracting the service from zip

### Configure your service to connect with the database
Open the extracted zip in your favourite IDE like IntelliJIDEA after which change the following things

1. Connecting to your database: Open `config/config.json` change the `"database_name"` to the name of you database
![image](https://user-images.githubusercontent.com/67927586/163379386-e3089321-5316-4a28-856f-bad87c4e282e.png)


2. Logging-in to your database: Open `run_local.sh ` and change your DB_USERNAME and DB_PASSWORD as shown in the image below
![image](https://user-images.githubusercontent.com/67927586/163379412-64b76a37-ca38-4886-8160-2c86c0d9191d.png)


### Generating the proto files
Use the following command to generate your proto files
```
protoc --go_out=zerotouch/golang/proto --go-grpc_out=zerotouch/golang/proto zerotouch/golang/proto/*.proto
```
If the above command runs successfully then it will generate two files `service_name.pb.go and service_name.pb.go`

### Finally Running your service!
Run the below command
```
sh run_local.sh 
```
If you did everything correctly, you will see the following in your terminal.
![image](https://user-images.githubusercontent.com/67927586/163379456-8cbd12e2-3e30-42f9-a2e7-ff0258cc7cae.png)


# Congrats! You just made your Microservice with minimal effort!
- Check out this [guide](/nurture-farm/laminar-web/wiki/Example-Generated-Service) for a sample e-commerce service generated using
laminar
- To understand the auto-generated code, follow this [guide](/nurture-farm/laminar-web/wiki/Overview-of-Generated-Files-by-Laminar)
- To look at the generated files view this [guide](/nurture-farm/laminar-web/wiki/Example-Generated-Files)
- Want to deploy your service? Follow this [guide](/nurture-farm/laminar-web/wiki/Deploying-your-Microservice)