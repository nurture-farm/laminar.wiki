## This guide assists you in running Laminar in local
### What You Need
1. Clone laminar with sub-modules
3. Be sure to be on Java 11
4. Your favourite IDE

### Changing configurations : 1. properties, jdbc and create local laminar db

#### 1. Clone repo with all submodules
```git
git clone --recurse git@github.com:nurture-farm/laminar.git
```

#### 2. Create laminarDB:

Run the below command to create laminarDB in your local
```sql
CREATE DATABASE `laminarDB` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
```


#### 3. application.properties
Open laminar-web repo in an IDE and navigate to `src/main/resources/application.properties`
![image](https://user-images.githubusercontent.com/67927586/163364737-404a4a6c-2e60-420e-89d8-8afb8458161d.png)
Now change `dbUrl`, `username`, `password` to your local database credentials. `localpath` will be the path of laminar-web in your computer.

#### 4. jdbc.config
In laminar-web nagivate to `jdbc.conf`
![image](https://user-images.githubusercontent.com/67927586/163364757-6644da04-dbb0-464b-bf50-1ed24416803c.png)
In this file you need to change connectionUrl, login and password. The database name should be same as in step1 and credentials should match with the step2.

### Building with Maven
Open laminar-grpc in an IDE and execute the below command `mvn clean install` after getting the `BUILD SUCCESS` in the terminal, go to laminar-web repo and repeat this step. It is important to note that you need to build the laminar-grpc first and then laminar-web (Make sure to stop the server if it is running at laminar-web in your local)

### Starting the server
After you build laminar-grpc and then laminar-web, its finally time to start the server and use Laminar! Navigate to laminar-web and execute the below command in the terminal

```
java -jar target/laminar-web-0.0.1-SNAPSHOT.jar 
```
![image](https://user-images.githubusercontent.com/67927586/163364785-8a69327a-5c4c-4e9c-ac7b-31bfbbe17916.png)

#### Accessing Laminar
Open your favourite browser and enter the following URL
```
localhost:8080/laminar
````
You will be able to see the below screen if you have followed all the steps correctly and the server is running!
![image](https://user-images.githubusercontent.com/67927586/163364811-47b4577a-fd51-46c2-a96a-0c7ab096ffab.png)
------

## **Congratulations! You just made Laminar run in your local!**
