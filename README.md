# 📚 API Testing with Postman

## Description

This project contains automated API tests created with Postman.

The collection validates:

- HTTP Status Codes
- Response Headers
- Response Time
- Business Logic Validation
- Environment Variables
- Collection Variables
- Data Driven Testing using CSV files

## Project Structure

```text
collections/
│
└── Practicas API.postman_collection.json

data/
│
└── books_authors_realistic_100.csv
```

## Features

### Add Book

Validations:

- Status Code 200
- Response Message Validation
- Response Time Validation
- Business Logic Validation

### Delete Book

Validations:

- JSON Schema Validation
- Successful Deletion Validation

## Data Driven Testing

The collection uses CSV data:

```csv
BookName,Author
1984,George Orwell
Dune,Frank Herbert
The Hobbit,J.R.R. Tolkien
```

## Technologies

- Postman
- JavaScript
- CSV
- REST APIs

## Author

Sebastian Salazar