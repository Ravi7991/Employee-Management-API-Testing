# Employee Management API Testing (Postman + Newman)

## Overview
This project automates testing of CRUD (Create, Read, Update, Delete) APIs for an Employee Management system using Postman and Newman.

## Setup Instructions
1. Install dependencies:
   ```bash
   npm install -g newman
   ```

2. Run the test suite:
   ```bash
   newman run Employee_API_Collection.json --iteration-data employee_data.json --reporters cli,html,json --reporter-html-export reports/employee_report.html --reporter-json-export reports/employee_report.json
   ```

## Files
- **Employee_API_Collection.json** – Postman collection with CRUD test cases.
- **employee_data.json** – Data-driven test input.
- **reports/** – Folder containing generated test reports.
