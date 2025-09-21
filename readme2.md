# 🚀 Deploying Spring Boot + MySQL App on AWS EC2

This guide walks through setting up an **AWS VM (EC2)**, configuring **MySQL**, building your **Spring Boot app** with **Maven**, and testing end-to-end.

---

## 1️⃣ Create AWS VM (EC2)

* Choose **Ubuntu 22.04 LTS**.
* Instance type: `t3.small` (or higher).
* Storage: 20–30 GB.
* Security Group (SG):

  * ✅ SSH (22) → Your IP
  * ✅ App (8080) → 0.0.0.0/0 (or your IP only)
  * ❌ Do **not** open MySQL (3306) to the world.

```bash
chmod 600 mykey.pem
ssh -i mykey.pem ubuntu@EC2_PUBLIC_IP
```

---

## 2️⃣ Update System

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install git unzip curl
```

---

## 3️⃣ Install JDK + Maven

```bash
sudo apt -y install openjdk-17-jdk maven
java -version
mvn -version
```

---

## 4️⃣ Get Your Code

```bash
git clone <YOUR_REPO_URL> bankapp
cd bankapp
mvn clean test
mvn -DskipTests package
```

If uploading jar manually:

```bash
scp -i mykey.pem target/*.jar ubuntu@EC2_PUBLIC_IP:/home/ubuntu/app.jar
```

---

## 5️⃣ Install MySQL

```bash
sudo apt -y install mysql-server
sudo systemctl enable --now mysql
sudo mysql
```

Inside MySQL prompt 👇

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'Root@123';
CREATE DATABASE bankappdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nakodtech'@'localhost' IDENTIFIED WITH mysql_native_password BY 'nakod1234';
GRANT ALL PRIVILEGES ON bankappdb.* TO 'nakodtech'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Test logins:

```bash
mysql -u root -p
mysql -u nakodtech -p
```

---

## 6️⃣ Update Spring Boot Config (`application.properties`)

```properties
spring.application.name=bankapp
spring.datasource.url=jdbc:mysql://localhost:3306/bankappdb?useSSL=false&serverTimezone=UTC
spring.datasource.username=nakodtech
spring.datasource.password=nakod1234
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.show-sql=true
```

Rebuild:

```bash
mvn -DskipTests package
```

---

## 7️⃣ Run the App

```bash
nohup java -jar target/bankapp-*.jar --server.port=8080 > app.log 2>&1 &
tail -f app.log
```

Open: 🌍 `http://EC2_PUBLIC_IP:8080`

---

## 8️⃣ Verify Data in MySQL

Open another terminal:

```bash
ssh -i mykey.pem ubuntu@EC2_PUBLIC_IP
mysql -u nakodtech -p
```

Inside MySQL:

```sql
USE bankappdb;
SHOW TABLES;
SELECT * FROM account LIMIT 10;
SELECT * FROM transaction LIMIT 10;
```

---

## 9️⃣ (Optional) Run as Service

```bash
sudo tee /etc/systemd/system/bankapp.service >/dev/null <<'UNIT'
[Unit]
Description=BankApp Spring Boot Service
After=network.target mysql.service

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/app.jar --server.port=8080
SuccessExitStatus=143
Restart=always
RestartSec=5
Environment=JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now bankapp
sudo systemctl status bankapp --no-pager
```

---

## 🔍 Quick Troubleshooting

* ❌ **Port blocked** → Check SG rules + `ss -lntp | grep 8080`.
* ❌ **DB auth errors** → Verify `mysql.user` auth plugin.
* ❌ **Schema missing** → Ensure `spring.jpa.hibernate.ddl-auto=update` or run migrations.

✅ You now have your Spring Boot + MySQL app running on AWS EC2!


🔑 mysql_native_password

It’s an authentication plugin in MySQL.

It stores passwords using a hashing algorithm (SHA1) and verifies users with the classic MySQL method.

This was the default method in MySQL before version 8.0.

🔄 Why it matters

Starting with MySQL 8.0, the default authentication plugin changed to caching_sha2_password, which is more secure.

However, some applications, libraries, or drivers (especially older ones, like older versions of Python’s mysql-connector or PHP’s mysqli) don’t support caching_sha2_password.

To keep compatibility, you can explicitly create a user with mysql_native_password.

📝 Example
CREATE USER 'nakodtech'@'localhost'
IDENTIFIED WITH mysql_native_password
BY 'nakod1234';


This means:

User: nakodtech

Host: only from localhost

Auth method: mysql_native_password plugin

Password: nakod1234 (hashed before storing)

🔒 Security Note

mysql_native_password is less secure than caching_sha2_password (because SHA1 is weaker).

If your drivers/app support caching_sha2_password, use it instead:

CREATE USER 'nakodtech'@'localhost'
IDENTIFIED WITH caching_sha2_password
BY 'nakod1234';


✅ In short:
mysql_native_password = old MySQL authentication method (SHA1-based) kept for backward compatibility.

👉 Do you want me to show you how to check which plugin your current MySQL users are using?