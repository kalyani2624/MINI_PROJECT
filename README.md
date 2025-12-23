# Helmet Detection Web Application

This project is a web application that uses a YOLOv8 model to detect whether people in images are wearing helmets. It features a React frontend and a FastAPI (Python) backend.

## Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/en/) (which includes npm)
- [Python](https://www.python.org/downloads/) (version 3.9 or higher)
- `pip` (Python package installer)

## How to Run the Application

To get the application running, you will need to start both the backend server and the frontend development server in separate terminals.

### 1. Backend Setup

The backend server is responsible for processing images with the machine learning model.

1.  **Navigate to the backend directory:**
    ```bash
    cd C:\Users\Kalyani\OneDrive\Documents\Hackathon\backend
    ```

2.  **Install Python dependencies:**
    It's recommended to use a virtual environment.
    ```bash
    # If you have a requirements.txt, you would run:
    pip install -r requirements.txt
    
    # For this project, install the necessary packages directly:
    pip install fastapi uvicorn python-multipart opencv-python supervision ultralytics numpy
    ```

3.  **Start the backend server:**
    ```bash
    uvicorn app.main:app --reload
    ```
    The server should now be running on `http://127.0.0.1:8000`.

### 2. Frontend Setup

The frontend provides the user interface for uploading and viewing images and results.

1.  **Navigate to the frontend directory:**
    ```bash
    cd C:\Users\Kalyani\OneDrive\Documents\Hackathon\frontend
    ```

2.  **Install Node.js dependencies:**
    ```bash
    npm install
    ```

3.  **Start the frontend server:**
    ```bash
    npm start
    ```
    A browser window should automatically open to `http://localhost:3000`, where you can use the application.

---
*Note: The backend must be running for the frontend application to function correctly.*
