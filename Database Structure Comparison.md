# 🗄️ Database Structure Comparison

Here’s a simple way to understand how **MySQL**, **MongoDB**, and **PostgreSQL** organize their data.

---

## 🐬 MySQL

* **Database (DB)** → contains **Tables**
* **Tables** → contain **Rows/Contents** (structured data)

📌 Example:

```sql
USE bankdb;
SHOW TABLES;
SELECT * FROM accounts;
```

---

## 🍃 MongoDB

* **Database (DB)** → contains **Collections**
* **Collections** → contain **Documents** (JSON-like contents)

📌 Example:

```js
use bankdb
show collections
db.accounts.find()
```

---

## 🐘 PostgreSQL

* **Database (DB)** → contains **Schemas**
* **Schemas** → contain **Tables**
* **Tables** → contain **Rows/Contents**

📌 Example:

```sql
\c bankdb
\dt public.*
SELECT * FROM accounts;
```

---

## ✅ Key Takeaways

* MySQL → **DB → Tables → Rows**
* MongoDB → **DB → Collections → Documents**
* PostgreSQL → **DB → Schemas → Tables → Rows**

✨ Different databases, but the goal is the same: **organizing and storing data**.
