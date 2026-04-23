# Agro-Tech Hub Business Management System (BMS)

A premium, full-stack enterprise solution designed for **Agro-Tech Hub** to streamline inventory tracking, sales management, and real-time business analytics.

> [!NOTE]
> This project is structured as a teaching tool for students to understand **Full-Stack Development**, **Relational Databases (MySQL)**, and **CRUD Operations**.



##  Tech Stack

- **Frontend**: React.js, Tailwind CSS (Styling), Framer Motion (Animations), Redux Toolkit (State Management).
- **Backend**: Node.js, Express.js.
- **Database**: MySQL (via XAMPP).
- **Authentication**: JSON Web Tokens (JWT) & Bcrypt password hashing.



##  Project Structure

```text
greenharvest-bms/
├── backend/                # Node.js Express Server
│   ├── .env                # Environment variables (DB credentials, JWT secret)
│   ├── server.js           # Main API entry point & Database logic
│   └── package.json        # Backend dependencies
├── frontend/               # React Vite Application
│   ├── src/
│   │   ├── components/     # UI Components (Dashboard, Navbar, etc.)
│   │   ├── store/          # Redux state management
│   │   └── App.jsx         # Main routing and logic
│   └── tailwind.config.js  # Styling configuration
└── database/               # SQL Scripts
    └── schema.sql          # Database structure & initial seed data
```



## Installation & Setup (XAMPP)

Follow these steps to set up the environment for development or examination.

### 1. Database Setup (MySQL)
1.  Open **XAMPP Control Panel** and start **Apache** and **MySQL**.
2.  Navigate to [http://localhost/phpmyadmin](http://localhost/phpmyadmin).
3.  Create a new database named `AgroTech_DB`.
4.  Select the database, go to the **Import** tab.
5.  Choose the `database/schema.sql` file from this project and click **Go**.

### 2. Backend Configuration
1.  Navigate to the `backend` directory:
    ```bash
    cd backend
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Ensure your `.env` file matches your local XAMPP settings:
    ```env
    DB_HOST=localhost
    DB_USER=root
    DB_PASS=
    DB_NAME=AgroTech_DB
    JWT_SECRET=your_super_secret_key
    PORT=5001
    ```
4.  Start the server:
    ```bash
    node server.js
    ```

### 3. Frontend Configuration
1.  Navigate to the `frontend` directory:
    ```bash
    cd frontend
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Start the development server:
    ```bash
    npm run dev
    ```
4.  Open [http://localhost:5173](http://localhost:5173) in your browser.



##  Default Credentials

Use these to access the protected dashboard:
- **Username:** `admin`
- **Password:** `admin123`

---

##  Operational Guidelines (For Students)

### 1. Authentication Flow
- The system uses **JWT**. Upon successful login, a token is stored in the browser.
- Protected routes (like adding products or recording sales) require this token in the `Authorization` header.

### 2. Product Management (CRUD)
- **Create**: Add new agricultural products with a unit price and category.
- **Read**: View a real-time list of all inventory.
- **Update**: Modify product details (name, price, category).
- **Delete**: Remove obsolete products from the catalog.

### 3. Stock Operations (Transactional Logic)
- **Stock-In**: When new supplies arrive, this operation adds to the `Current_Stock` and logs the supplier details.
- **Stock-Out (Sales)**: When a product is sold, the system checks if enough stock is available. If yes, it decrements the `Current_Stock` and records the customer information.

### 4. Demo Mode (Fallback)
- If the database connection fails, the system automatically enters **Demo Mode**.
- It uses mock data to allow UI testing without a live database connection—perfect for quick demonstrations!



##  Exam Tips
- **Database Integrity**: Always check the `Current_Stock` before performing a `Stock-Out` operation.
- **State Management**: Notice how the Redux store updates immediately after a successful API call.
- **Error Handling**: Look at `server.js` to see how the system handles database connection errors gracefully.


##  Exam Task Description

To complete your examination, follow these sequential steps:

1.  **Environment Setup**: Successfully clone/pull the repository and set up the MySQL database using XAMPP.
2.  **System Activation**: Configure the `.env` file and ensure both the backend and frontend are running without errors.
3.  **Data Entry**:
    - Add at least **5 unique products** via the Product Management interface.
    - Perform a **Stock-In** operation for each to initialize inventory.
4.  **Transaction Verification**:
    - Execute **3 Stock-Out (Sales)** transactions.
    - Verify that the Dashboard stats reflect the changes in real-time.
5.  **Quality Check**: Ensure the "Low Stock" alerts are triggered correctly by reducing a product's stock below 10.



##  Final Instruction
**Pull the project now, follow the guidelines, and be shining (Shungin)! **



##  License
This project is for educational purposes under Agro-Tech Hub.
