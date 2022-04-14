## This guide gives you an eCommerce service generated using the Laminar
### What you need
1. 5 mins
2. [Download](https://drive.google.com/file/d/1MWvkGA730PjGsLCe6xb1rvgXbptJh4CC/view) the zip and extract it
3. Your favourite IDE

### Problem statement 
The application should be able to support the following features:
* Any user should be able to sign up, log in and log out.
* Logged-in users should be able to browse products.
* Logged-in user should have a shopping cart where the user should be able to add multiple products.
* User should have the ability to checkout and total payable should be displayed while checkout
* User should have the following attributes: name, user id, address, date of birth
* The product should have the following attributes: name, product id, description, and price
* User and Product information should be persisted in-memory 
* The console should have an option for all the operations mentioned above

### Apart from the auto-generated code by Laminar, the following code is written to solve the problem statement

### `core/golang/entities`
1. Cart.go
2. User.go

### `core/golag/services`
1. Authenticator.go
2. AuthenticatorImplementor.go
3. CartProcessor.go
4. CartProcessorInterface.go
5. Constants.go
6. CreateClient.go
7. ECommerce.go
8. UserProcessor.go
9. WarehouseProcessor.go

It is recommended for you to go and explore these files before moving forward

### Creating the database and tables
Before you use this service you need to create the Database and tables that this service use.

Run this command to create a database named eCommerce
```sql
CREATE DATABASE `eCommerce` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
```
Now select the `eCommerce` database and run the following commands to create the tables we would be needing in our e-commerce service

```sql
CREATE TABLE `userInfo` (
  `id` int NOT NULL,
  `password` varchar(45) NOT NULL,
  `address` varchar(45) NOT NULL,
  `dob` varchar(45) NOT NULL,
  `isAdmin` varchar(10) NOT NULL,
  `firstname` varchar(45) NOT NULL,
  `lastname` varchar(45) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE `warehouse` (
  `productid` int NOT NULL,
  `name` varchar(45) NOT NULL,
  `description` varchar(150) NOT NULL,
  `price` double NOT NULL,
  `quantity` int NOT NULL,
  PRIMARY KEY (`productid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

```

### Starting the server 
Navigate to `zerotouch/golang` and run the below command to fire the server up
```
sh run_local.sh
```

### Using the service
After starting the server, open a new terminal for your client. Now navigate to `grpcClient` and run the below command 
 
```
go run grpcClient.go 
```
### Congrats! Now follow the instructions on the terminal and use the service!
![image](https://user-images.githubusercontent.com/67927586/163379862-a9cad1fe-bfcf-4f0c-bbd4-c3348bed3d41.png)

To understand the auto-generated file, follow this [guide](/nurture-farm/laminar-web/wiki/Overview-of-Generated-Files-by-Laminar).
