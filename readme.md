# Three-Tier Architecture Deployment On AWS 

## Overview 
This project demonstrates a **Three-Tier Web Architecture** deployed on **Amazon Web Services (AWS)** using **EC2, RDS, VPC, and JDBC**.  
It follows the classic architecture pattern — **Presentation Layer → Application Layer → Database Layer**, ensuring scalability, modularity, and security.

## Architecture Overview 
![images](./Images/Screenshot%202025-11-10%20114240.png)

This project deploys a Java-based 3-tier web application on AWS with:

* Presentation Layer : 
     - Runs on an EC2 instance within a public subnet 

* Application layer :
     - Run on an separate EC2 instance in aprivate subnet

* Data Layer : 
     - Hosted using **Amazon RDS** inside a private subnet 
--- 

### What is a Three-Tier Architecture 
   The Three-Tier Architecture is a classic and widely used software architecture pattern that separates an application into three logical and often physically separate computing layers. This separation of concerns is fundamental for building systems that are scalable, secure, and maintainable.

----
## Step-by-Step Deployment 

### Step 1 : Create VPC 
1. **VPC** : `10.0.0.0/16` 
![my image](./Images/Screenshot%202025-11-11%20123847.png)

     - Click on your VPC -> Create VPC 
     - Provide a name for the VPC and also the IPV4 CIDR (10.0.0.0/16). Then click on create VPC  

2. **Subnet** : 
      - Public Subnet (Proxy Server) : `10.0.0.0/20`
      - Private Subnet 1  (App Server) : `10.0.16.0/20` 
      - Private Subnet 2  (DB Server)  : `10.0.32.0/20`

![my image](./Images/Screenshot%202025-11-11%20124839.png)


3. **Internet Gateway** : Create and Attach to VPC 

![my image](./Images/Screenshot%202025-11-11%20125016.png)

4. **NAT Gateway** : Create in public subnet (Use Elactic IP)

![my image](./Images/Screenshot%202025-11-11%20125314.png)


5. **Route Tables**  : Create Two Route Tables : Public Route Table And Private Route Table 
     - Add route of internet gateway in public route table 
     - Add route of NAT gateway in private route table 

![my image](./Images/Screenshot%202025-11-11%20125052.png)

![my image](./Images/Screenshot%202025-11-11%20125434.png)

---

### Step 2 : Security Group

 In EC2 Create Security Group and Allow (SSH , HTTP , MYSQL , TOMCAT)

![my image](./Images/Screenshot%202025-11-11%20125930.png)
---
### Step 3 : Create RDS Database   
1. Go to RDS -> Create Database 

2. Choose Database Creation Method 
     - Select Standard Create 

3. Engine Options : 
    - Choose Mariadb as the database engine 
    - Select Mariadb version you need (latest recommended)

4. Templates : 
    - Free Tier (For Testing)

5. Settings : 
     - DB instance identifier : Three-Tier-RDS
     - Master Username : Admin 
     - Credentials Management : Self-Managed & Check in auto generate password 

6. Connectivity : 
     - Choose your VPC 
     - Public Access : No
     - VPC Security Group : Select Existing One 

7. Create Database : 
     - Click Create Database 
     - Save Password 

![my image](./Images/Screenshot%202025-11-11%20130535.png)
---

### Step 4 : Launch EC2 Instance

- Proxy Server (Jump Server)
- App Server 
- DB Server 

![my image](./Images/Screenshot%202025-11-11%20130913.png)

1. Copy SSH key to Proxy Server 
- Copy your key file to the proxy server for connecting private instances : 

   ```
   scp -i <your-key> <your-key> ec2-user@<proxy-public-ip>:/home/ec2-user

- SSH into the proxy server : 

   ```
   ssh -i <your-key> ec2-user@<proxy-Public-IP>  

- From the Proxy , SSh into App and DB Server 

  ```
  ssh -i <your-key> ec2-user@<private-ip-of-app-server>
  ssh -i <your-key> ec2-user@<private-ip-of-db-server>
---
### Step 5 : Setup Proxy-Server
* **Install Nginx :** 

  ```
  sudo yum update 
  sudo yum install nginx -y 

* **Edit nginx.conf file :** 
   ```
   sudo vim /etc/nginx/nginx.conf

* **Edit Server Block** ( To forward traffic to app server ) **:** 
  ```
  server {
    listen 80;
    location / {
        proxy_pass http://<private-ip-of-app-server>:8080/student/;
    }
  }

* **Restart Nginx :** 
   ```
   sudo systemctl restart nginx
   sudo systemctl enable nginx

---

### Step 6 : Setup App-Server

* **Install Java :** 

   ```
   sudo yum update
   sudo yum install java -y
   java --version

* **Download Tomcat :** 
   ```
   sudo curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.111/bin/apache-tomcat-9.0.111.tar.gz

* **Extract Tomcat :** 
    ```
    sudo tar -xvzf <file-name> 

* **Deploy Application Code :** 
  ```
  cd /opt/tomcat/webapps
  curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/student.war

* **Move Tomcat Folder & Start Service :** 
    ```
    sudo mv <file-name>  /opt/tomcat
    cd /opt/tomcat/bin
    ./catalina.sh start

* **Access Application :** 
    - Application runs on : 
    ```
    http://<public-ip-of-proxy-server>:8080/student/

---
### Step 7 : Setup Database-Server

* **Install Mysql :**

    ```
    sudo yum install mariadb105-server -y
   sudo systemctl start mariadb
   sudo systemctl enable mariadb

* **Connect RDS To DB Server :** 

   ```
   sudo mysql -h <end-point-of-rds> -u admin  -p 

* **Create Database & Table :**
       
    ```
    create database studentapp;
    use studentapp;
    CREATE TABLE if not exists students(student_id INT NOT NULL AUTO_INCREMENT,
    student_name VARCHAR(100) NOT NULL,
    student_addr VARCHAR(100) NOT NULL,
    student_age VARCHAR(3) NOT NULL,
    student_qual VARCHAR(20) NOT NULL,
    student_percent   VARCHAR(10) NOT NULL,
    student_year_passed VARCHAR(10) NOT NULL,    
    PRIMARY KEY (student_id)
    );
---
### Step 8 : Install JDBC Connector On App Server 
     
  ```  
   cd  /opt/tomcat/lib
   sudo curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/mysql-connector.jar

``` 

---

### Step 9 : Configure in context.xml and add JDBC Resources 

```
cd /opt/tomcat/conf
vim context.xml
<Resource name="jdbc/TestDB"           
          auth="Container" 
          type="javax.sql.DataSource"
          maxTotal="500" 
          maxIdle="30"
          maxWaitMillis="1000"
          username="admin"
          password="12345678" 
          driverClassName="com.mysql.jdbc.Driver"
          url="jdbc:mysql://endpoint:3306/studentapp?useUnicode=yes&amp;characterEncoding=utf8"/>

```
### Step 10 : Restart Tomcat 

```
cd /opt/tomcat/bin
./catalina.sh stop
./catalina.sh start
```
---

### Verification : 

* **Open Browser :** http://< proxy-server-public-ip >/student/

---

### Output : 
![my image](./Images/Screenshot%202025-11-11%20140905.png)

![my image](./Images/Screenshot%202025-11-11%20171821.png)

![my image](./Images/Screenshot%202025-11-11%20172102.png)

---
### Summary : 
 This project demonstrates the deployment of a Three-Tier Web Architecture on Amazon Web Services (AWS) using EC2, RDS, VPC, and JDBC . The architecture consists of three layers — A Proxy (Nginx) server for routing, an Application (Tomcat) server for business logic, and a Database (MySQL/RDS) server for data storage. The setup ensures high security by isolating each tier in separate subnets — only the proxy has public access, while the app and database remain private.
Nginx forwards user requests to the application server, which connects securely to the MySQL database via a JDBC connector.

---