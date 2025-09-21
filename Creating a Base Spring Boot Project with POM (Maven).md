# 🌱 Creating a Base Spring Boot Project with POM (Maven)

You can easily generate a **base `pom.xml`** for a Spring Boot project using **Spring Initializr**.

👉 Link: [https://start.spring.io/](https://start.spring.io/)

---

## 📝 Steps

### 1️⃣ Open Spring Initializr

* Go to 👉 [https://start.spring.io/](https://start.spring.io/)
* You’ll see options to configure your project.

### 2️⃣ Select Project Type

* Choose **Maven** (since we want a `pom.xml` file).

### 3️⃣ Choose Language

* Pick **Java** ☕

### 4️⃣ Set Spring Boot Version

* Select the latest stable release (e.g., **3.5.6** ✅).

### 5️⃣ Fill in Project Metadata

* **Group:** `com.example`
* **Artifact:** `demo`
* **Name:** `demo`
* **Description:** `Demo project for Spring Boot`
* **Package name:** auto-generated from Group + Artifact

### 6️⃣ Add Dependencies

* Click **Add Dependencies** ➕
* Choose what you need (examples):

  * **Spring Web** 🌐 → build REST APIs
  * **Spring Data JPA** 📊 → database persistence
  * **MySQL Driver** 🐬 → connect to MySQL
  * **Spring Boot DevTools** 🔄 → auto-restart during development

### 7️⃣ Generate Project

* Click **GENERATE** ⬇️
* A `.zip` file will be downloaded.
* Extract it and open in your IDE (IntelliJ, VS Code, Eclipse).

### 8️⃣ Explore `pom.xml`

Your project now has a **`pom.xml`** with Spring Boot parent configuration:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.6</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>
```

It will also include the dependencies you selected.

---

## ✅ Key Notes

* Use `mvn clean install` to build.
* Run the app with:

```bash
mvn spring-boot:run
```

* Edit `src/main/resources/application.properties` to configure DB and other settings.

---

✨ Now you have a **base Spring Boot project** with `pom.xml` ready to start coding!
