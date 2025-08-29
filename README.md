# Expense Management System

This project is an expense management system that 
consist of a Streamlit frontend application and a FastAPI backend server.

## Project Structure

- **frontend/**: Contains the Streamlit application code.
- **backend/**: Contains the FastAPI backend server code.
- **tests/**:Contains the test cases for the both frontend and backend.
- **requirements.txt**:List the required Python Packages.
- **README.md**: Provides an overview and instructions for the project.

## Setup Instructions

# 1. Clone the repository:
git clone https://github.com/yourusername/expense-management-system
cd expense-management-system

# 2. Install dependencies:
pip install -r requirements.txt

# 3. Run the FastAPI server:
uvicorn server.server:app --reload

# 4. Run the Streamlit app:
streamlit run frontend/app.py


