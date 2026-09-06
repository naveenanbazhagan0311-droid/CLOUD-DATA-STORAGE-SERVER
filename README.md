CLOUD DATA STORAGE SERVER

REG NO : 212224240093

NAME : MOHANA K.V.S.L

AIM

To create and configure an Amazon RDS MySQL DB instance with Multi-AZ deployment, connect it to a web application using a security group and DB subnet group, and perform CRUD (Create, Read, Update, Delete) operations on the database through the application.

ALGORITHM

1.Log in to the AWS Management Console.

2.Create a DB Security Group allowing MySQL (3306) access from the Web Security Group.

3.Create a DB Subnet Group with subnets in two Availability Zones.

4.Launch an Amazon RDS MySQL Multi-AZ DB instance.

5.Configure the DB instance with the required username, password, and database name. Wait until the database status becomes Available and copy the endpoint.

6.Open the provided web application using the Web Server IP.

7.Enter the RDS endpoint, database name, username, and password.

8.Connect the application to the database.

9.Test the application by adding, editing, viewing, and deleting records.

OUTPUT


<img width="602" height="524" alt="image" src="https://github.com/user-attachments/assets/e3ae36c5-a8f9-4449-bf18-c5b48455ed41" />
<img width="600" height="523" alt="image" src="https://github.com/user-attachments/assets/a7a40182-e71d-4448-a03a-b5ab6314aeb2" />
<img width="602" height="581" alt="image" src="https://github.com/user-attachments/assets/be2c661a-f059-4d5b-82ce-c062d02f8a34" />
<img width="598" height="520" alt="image" src="https://github.com/user-attachments/assets/d9b467f6-5c2f-4c1f-a281-ed2ac11a4036" />
<img width="599" height="570" alt="image" src="https://github.com/user-attachments/assets/4e71ba9c-0b67-4458-8143-8d3d5a65e605" />
<img width="1011" height="596" alt="image" src="https://github.com/user-attachments/assets/fe5a55da-d420-420f-86ec-c87d0f4f320e" />

RESULT The Amazon RDS MySQL Multi-AZ DB instance was successfully created and connected to the web application, and CRUD operations were performed successfully on the database.
