# 📚 Booknest – Cloud-Native Spring Boot Application with AWS RDS (PostgreSQL)

Booknest is a simple Spring Boot RESTful API designed to demonstrate real-world integration with **AWS cloud infrastructure**, particularly **Amazon RDS** using **PostgreSQL**. It also leverages secure environment configuration with `.env` files and IntelliJ Run Configurations.

---

## ✅ Features

- ✅ CRUD API for managing books
- ✅ Connected to **AWS RDS PostgreSQL** database
- ✅ Secure config management via **.env**
- ✅ Live cloud database (accessible from anywhere)
- ✅ Swagger/OpenAPI for API testing
- ✅ IntelliJ environment variable configuration
- ✅ Follows Clean Code and Layered Architecture principles

---

## 🧠 Why This Project?

This project simulates **real-world backend development in cloud environments**, especially:

- 🔗 Connecting backend applications to remote cloud databases
- 🔒 Managing secure credentials with environment variables
- 🌍 Deploying services that are accessible over the internet
- ⚙️ Configuring AWS-level access with **Security Groups**

---

## ☁️ Technologies Used

| Category          | Technology                      |
|------------------|----------------------------------|
| Backend          | Java 17, Spring Boot             |
| API Docs         | Swagger / OpenAPI                |
| Database         | PostgreSQL (AWS RDS)             |
| Cloud Platform   | AWS                              |
| Cloud Services   | Amazon RDS, **Security Groups**  |
| Config Management| .env, application.yml            |
| IDE              | IntelliJ IDEA                    |
| Build Tool       | Maven                            |

---

## ⚙️ AWS Configuration Details

### ✅ Amazon RDS
- ✅ PostgreSQL database created in **eu-north-1** region
- ✅ Public access enabled
- ✅ Endpoint URL connected through Spring Boot

### ✅ AWS Security Group
- 🔐 Opened **TCP port 5432**
- ✅ Allowed access from specific IP / or all IPs (0.0.0.0/0)
- 💡 This is **required** to let your Spring Boot app connect to the cloud database

---

## 🔐 Environment Configuration

All sensitive values are stored in a `.env` file (not committed to GitHub):

```dotenv
DB_URL=jdbc:postgresql://your-rds-endpoint:5432/postgres
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password 

```
## Running the Project
1.	 Clone the repo
2.	 Create .env file in root directory
3.	 Fill in your DB credentials
4.	 In IntelliJ:
•	Open Run > Edit Configurations
•	Add .env file under Environment Variables
5.	Run the project  
---
## Swagger UI

### Access all endpoints at:

```yaml
http://localhost:8080/swagger-ui/index.html
``` 

# Useful AWS Links
- [Amazon RDS Console](https://console.aws.amazon.com/rds)
- [AWS Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)