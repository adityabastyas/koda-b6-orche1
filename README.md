# Node Express EJS CRUD

Simple blog CRUD application built with **Node.js, Express, MongoDB, and EJS**.
This project is containerized using **Docker** and **Docker Compose**.

## Features

* Create blog
* Read blog
* Update blog
* Delete blog
* MongoDB database
* Dockerized app

## Requirements

Pastikan sudah terinstall:

* Docker
* Docker Compose

## How to Run

1. Clone repository

```bash
git clone <repository-url>
cd Node-Express-EJS-CRUD
```

2. Build dan jalankan container

```bash
docker compose up --build
```

3. Buka browser

```
http://localhost:3000/blogs
```

Aplikasi akan berjalan di **port 3000**.

## Services

Project ini menggunakan dua service:

* **app2** → aplikasi Node.js Express
* **mongo1** → database MongoDB

MongoDB akan berjalan di port:

```
27017
```

## Database Connection

Aplikasi terhubung ke MongoDB menggunakan mongoose:

```
mongodb://mongo1:27017/blogDB
```

`mongo1` adalah nama service MongoDB di docker-compose.

## Stop Application

Untuk menghentikan container:

```bash id="stopapp"
docker compose down
```

## Author

Aditya Bastyas
