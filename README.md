# 🐳 MySQL with Docker Volume Persistence

A hands-on DevOps project demonstrating how to run MySQL inside Docker with persistent storage using Docker Volumes.

This project proves that:

- Containers are temporary
- Volumes are persistent
- Database data survives container deletion

---

## 📦 Project Overview

This setup includes:

- Custom MySQL Docker Image
- Named Docker Volume
- Database + Table creation
- Data persistence validation
- Container deletion and recreation test

---

## 🧱 Tech Stack

- Docker
- MySQL 8
- Named Volumes
- Git & GitHub

---

## 🛠 Dockerfile

```dockerfile
FROM mysql:8

ENV MYSQL_ROOT_PASSWORD=1234
ENV MYSQL_DATABASE=devopsdb

EXPOSE 3306
```

---

## 🚀 Build the Image

```bash
docker build -t my-mysql-image .
```

---

## 💾 Create Volume

```bash
docker volume create mysqlvolume
```

---

## ▶ Run Container with Volume

```bash
docker run -d \
--name mysql-container \
-p 3306:3306 \
-v mysqlvolume:/var/lib/mysql \
my-mysql-image
```

---

## 🗄 Create Database & Table

```sql
CREATE DATABASE devopsdb;
USE devopsdb;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    role VARCHAR(50),
    salary INT
);

INSERT INTO employees (name, role, salary)
VALUES ('DevOps Engineer', 'Infrastructure', 90000);
```

---

## 🔁 Persistence Test

1. Delete container:

```bash
docker rm -f mysql-container
```

2. Recreate container with same volume:

```bash
docker run -d \
--name mysql-reborn \
-p 3307:3306 \
-v mysqlvolume:/var/lib/mysql \
my-mysql-image
```

3. Verify data still exists.

---

## 🧠 Key Concept

| Component | Role |
|-----------|------|
| Image | Blueprint |
| Container | Running Process |
| Volume | Persistent Storage |
| `/var/lib/mysql` | MySQL Data Directory |

Deleting a container does NOT delete volume data.

Deleting the volume WILL delete database data.

---

## 🎯 Learning Outcomes

- Understanding Docker volumes
- Data persistence in containers
- MySQL container configuration
- Infrastructure isolation principles
- Practical DevOps workflow

---

## 📌 Author

Built as part of hands-on Docker practice for DevOps skill development.
