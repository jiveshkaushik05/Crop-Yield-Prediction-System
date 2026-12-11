
# 🌾 Crop Yield Prediction System

A web-based Crop Yield Prediction System that helps farmers estimate crop yield using environmental and soil-related information such as rainfall, temperature, soil pH, soil type, and farming practices.

The project provides a simple interface where farmers can register, log in, enter agricultural details, and receive an estimated crop yield.

## 📌 Project Overview

Agriculture is highly dependent on environmental and soil conditions. Understanding these factors can help farmers make better agricultural decisions.

The Crop Yield Prediction System is designed to accept important agricultural parameters and calculate an estimated crop yield in tonnes per hectare.

## ✨ Features

- **Farmer Registration:** Allows new farmers to create an account.
- **Farmer Login:** Provides a login interface for registered farmers.
- **Crop Information:** Accepts the crop name and soil type.
- **Environmental Inputs:** Collects rainfall, temperature, and soil pH.
- **Farming Practices:** Accepts information about farming practices.
- **Yield Estimation:** Calculates estimated crop yield using the provided inputs.
- **MySQL Database:** Stores farmer details and prediction records.
- **Simple Interface:** Provides an easy-to-use web interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | User interface styling |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | Server and routing |
| MySQL | Database management |
| mysql2 | MySQL connectivity |
| Cookie Parser | Cookie handling |
| Body Parser | Processing form data |

## 📂 Project Structure

```text
Crop-Yield-Prediction-System/
│
├── index.html          # Main crop prediction page
├── index.js            # Backend server and application logic
├── login.html          # Farmer login page
├── register.html       # Farmer registration page
├── package.json        # Project dependencies and scripts
├── package-lock.json   # Dependency lock file
└── README.md           # Project documentation
```

## ⚙️ Application Workflow

1. Farmer opens the application.
2. Farmer registers or logs into an account.
3. Farmer enters agricultural information.
4. The application sends the information to the backend.
5. The backend processes the submitted values.
6. An estimated crop yield is calculated.
7. The prediction is stored in the MySQL database.
8. The estimated result is displayed to the farmer.

## 🧮 Yield Calculation

The current implementation uses a basic weighted formula:

```javascript
predicted_yield =
  (rainfall * 0.5) +
  (temperature * 2) +
  (ph * 1.5);
```

The result is rounded to two decimal places.

**Note:** This is a basic formula-based estimation, not a trained machine learning model. Its coefficients have not been established through agricultural model validation.

## 🗄️ Database

The application uses MySQL to store farmer information and prediction records.

The backend expects two database tables:

### 1. Farmer Table
Stores:
- Farmer ID
- Name
- Email
- Password

### 2. Prediction Table
Stores:
- Prediction ID
- Farmer ID
- Crop Name
- Soil Type
- Soil pH
- Rainfall
- Temperature
- Farming Practice
- Predicted Yield

## 🚀 Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- MySQL Server
- Visual Studio Code
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/jiveshkaushik05/Crop-Yield-Prediction-System.git
```

### Step 2: Open the Project

```bash
cd Crop-Yield-Prediction-System
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure MySQL

Create a database:

```sql
CREATE DATABASE cropdb;
USE cropdb;
```

Create the required tables:

```sql
CREATE TABLE farmer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150) UNIQUE,
    password VARCHAR(255)
);

CREATE TABLE prediction (
    id INT AUTO_INCREMENT PRIMARY KEY,
    farmer_id INT,
    crop_name VARCHAR(100),
    soil_type VARCHAR(100),
    ph DECIMAL(4,2),
    rainfall DECIMAL(10,2),
    temperature DECIMAL(5,2),
    practice_type VARCHAR(100),
    predicted_yield DECIMAL(10,2),
    FOREIGN KEY (farmer_id) REFERENCES farmer(id)
);
```

### Step 5: Configure Database Connection

Update the MySQL connection settings in `index.js` according to your local database credentials.

Do not use default or hardcoded credentials in a production environment.

### Step 6: Run the Application

```bash
npm start
```

The server is configured to run at:

```text
http://localhost:3000
```

**Important:** The current server serves static files from a `public` directory, while the HTML files are currently in the repository root. Move the HTML files into a `public` folder before running, or update the static-file configuration in `index.js` to match their location.

## 🔮 Future Improvements

- Integration of machine learning models for more accurate yield predictions.
- Historical agricultural data analysis.
- Crop-specific prediction models.
- Weather API integration.
- Farmer prediction history and dashboard.
- Improved data visualization.
- Better authentication and password security.
- Responsive design for mobile devices.

## 🎯 Project Objective

The main objective of this project is to develop a simple web-based system that demonstrates how environmental and soil-related information can be used to estimate agricultural crop yield.

## 👨‍💻 Author

**Jivesh Kaushik**

GitHub: [jiveshkaushik05](https://github.com/jiveshkaushik05)

---

⭐ If you find this project useful, feel free to explore the repository.
