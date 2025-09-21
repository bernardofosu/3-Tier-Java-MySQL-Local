# 🌍 Enable Remote MySQL Access on AWS EC2

Sometimes you want to connect to MySQL **from outside the EC2 instance** (e.g., from your laptop or another server). By default, MySQL only listens on `localhost`. Here’s how to safely enable it. 🔐

---

## 1️⃣ Create a User for Remote Access

In the MySQL prompt as `root`:

```sql
-- Allow one specific IP (recommended)
CREATE USER 'nakodtech'@'203.0.113.45' IDENTIFIED WITH mysql_native_password BY 'nakod1234';

-- Or allow a whole subnet (less secure)
CREATE USER 'nakodtech'@'192.168.1.%' IDENTIFIED WITH mysql_native_password BY 'nakod1234';

-- Or allow from anywhere (⚠️ NOT secure, only for testing)
CREATE USER 'nakodtech'@'%' IDENTIFIED WITH mysql_native_password BY 'nakod1234';

GRANT ALL PRIVILEGES ON bankappdb.* TO 'nakodtech'@'203.0.113.45';
FLUSH PRIVILEGES;
```

---

## 2️⃣ Configure MySQL to Listen on All Interfaces

Edit MySQL config (Ubuntu):

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Find this line:

```ini
bind-address = 127.0.0.1
```

Change it to:

```ini
bind-address = 0.0.0.0
```

Save ➝ restart MySQL:

```bash
sudo systemctl restart mysql
```

---

## 3️⃣ Open Port 3306 in AWS Security Group

* Go to **EC2 → Security Groups**.
* Add **Inbound Rule**:

  * Type: MySQL/Aurora (TCP 3306)
  * Source: Your IP (✅ safest) OR 0.0.0.0/0 (⚠️ never recommended).

If you use UFW firewall on the server:

```bash
sudo ufw allow from 203.0.113.45 to any port 3306 proto tcp
```

---

## 4️⃣ Connect from Outside (CLI)

From your laptop or another host:

```bash
mysql -h <EC2_PUBLIC_IP> -u nakodtech -p
```

Or via JDBC in Spring Boot:

```properties
spring.datasource.url=jdbc:mysql://<EC2_PUBLIC_IP>:3306/bankappdb?useSSL=false&serverTimezone=UTC
spring.datasource.username=nakodtech
spring.datasource.password=nakod1234
```

---

## 5️⃣ Connect via MySQL Workbench 🖥️

1. Open **MySQL Workbench** on your laptop.
2. Click **➕** to add a new connection.
3. Fill in the details:

   * **Connection Name**: BankAppDB (or any name)
   * **Hostname**: `<EC2_PUBLIC_IP>`
   * **Port**: `3306`
   * **Username**: `nakodtech`
   * **Password**: click **Store in Vault…** and enter `nakod1234`
4. Test Connection ✅
5. Save and Connect.

You should now see `bankappdb` and its tables remotely.

---

## ✅ Safer Alternatives

* 🔒 **Whitelist only your client IP** in SG.
* 🔑 Use **SSH Tunneling**:

  ```bash
  ssh -i mykey.pem -L 3306:127.0.0.1:3306 ubuntu@EC2_PUBLIC_IP
  ```

  Then connect locally:

  ```bash
  mysql -h 127.0.0.1 -P 3306 -u nakodtech -p
  ```

  Or in Workbench → set **Hostname** = `127.0.0.1`, Port = `3306`.
* ☁️ Use **Amazon RDS** for production instead of managing MySQL manually.

---

✨ You’re now ready to connect securely to MySQL from outside your AWS EC2 instance, including via **MySQL Workbench**!
