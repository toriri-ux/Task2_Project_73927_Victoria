# First REST API with Spring Boot

This project is a beginner-friendly RESTful API built with **Java** and **Spring Boot**. It demonstrates the fundamental principles of REST architecture on a product catalog. The goal of this project is to understand how to create and manage REST APIs using Spring Boot.

##  Features

- Creates new products
- Retrieves products
- Updates existing products
- Deletes products
- Uses H2 in-memory database
- Easy to test with tools like Postman or Swagger

## Technologies Used

- Java 17+
- Spring Boot
- Maven
- H2 Database
- Spring Web

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Java 17 or higher
- Maven

### Run the Application

```bash
git clone <https://github.com/toriri-ux/Task2_Project_73927_Victoria.git>
cd Task2Application
./mvnw spring-boot:run
```

The server will start at `http://localhost:8080`.

## Database Access (H2 Console)

The application uses an H2 in-memory database. You can access the H2 console at:

```
http://localhost:8080/console
```
## Getting Data using postman
```POST|http://localhost:8080/api/v1/products ```

-Ensure it is using JSON 

-It is in the 'Body' tab

-Syntax : {"name":"Product name"}

## Viewing products
``` GET|http://localhost:8080/api/v1/products```

-Ensure it is under the 'Params' tab

## Screenshots
![postman post data.jpg](src/main/resources/static/postman%20post%20data.jpg)
![postman get data.jpg](src/main/resources/static/postman%20get%20data.jpg)
![localhost h2 console.jpg](src/main/resources/static/localhost%20h2%20console.jpg)