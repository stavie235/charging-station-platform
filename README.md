# EV Charging Station Management System

A comprehensive, full-stack web application designed for managing Electric Vehicle (EV) charging stations, sessions, and user interactions. This system was developed as a robust software engineering project, demonstrating modern web development practices, microservices architecture concepts, and full-stack integration.

## 🚀 Features

*   **RESTful API**: A complete backend API built with Node.js and Express, supporting complex queries, data aggregation, and secure user management.
*   **Interactive Frontend**: A dynamic React-based user interface for visualizing charging station locations (via Leaflet maps), managing sessions, and monitoring system status.
*   **CLI Client**: A powerful Command Line Interface tool written in Go for system administrators to perform health checks, manage users, and import data.
*   **Database Management**: robust data modeling using MongoDB and Mongoose for efficient storage of user profiles, charging points, and historical session data.
*   **Security**: Implementation of authentication and authorization protocols using JWT (JSON Web Tokens).

## 🛠 Technology Stack

### Backend
*   **Runtime**: Node.js
*   **Framework**: Express.js
*   **Database**: MongoDB (with Mongoose ODM)
*   **Authentication**: JSON Web Tokens (JWT), bcrypt

### Frontend
*   **Library**: React.js
*   **Build Tool**: Vite
*   **Maps Integration**: Leaflet / React-Leaflet
*   **Styling**: CSS Modules / Standard CSS

### CLI Client
*   **Language**: Go (Golang)
*   **Features**: System administration, Data import/export, Health monitoring

## 📂 Project Structure

*   `back-end/`: Contains the Node.js/Express API logic, models, and controllers.
*   `front-end/`: The React application source code.
*   `cli-client/`: Source code for the Go-based command-line interface.
*   `documentation/`: Architectural diagrams, API specifications (OpenAPI/Swagger), and requirements documents.

## 🔧 Getting Started

### Prerequisites
*   Node.js (v18+)
*   MongoDB (v5+)
*   Go (v1.20+) - *Optional, for CLI client*

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/your-username/ev-charging-management-system.git
    cd ev-charging-management-system
    ```

2.  **Install Backend Dependencies**
    ```bash
    cd back-end/api
    npm install
    ```

3.  **Install Frontend Dependencies**
    ```bash
    cd front-end
    npm install
    ```

### Running the Application

1.  **Start the Backend Server**
    ```bash
    # From back-end/api directory
    npm start
    ```

2.  **Start the Frontend Development Server**
    ```bash
    # From front-end directory
    npm run dev
    ```

3.  **Access the Application**
    *   Frontend: `http://localhost:5173`
    *   API: `http://localhost:9876`

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
