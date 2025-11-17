## 🚀 Getting Started

Follow these steps to set up and run the project locally.

### Prerequisites

You need **Python 3.x** installed on your system.

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/Tripti12here/studentstudyportal-]
    cd [cd Studentstudyportal]
    ```

2.  **Set up Virtual Environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate 
    ```

3.  **Install Dependencies:**
    Make sure you have a `requirements.txt` file (or `req.txt`) with all packages listed.
    ```bash
    pip install -r requirements.txt 
    ```

4.  **Database Setup:**
    ```bash
    python manage.py makemigrations 
    python manage.py migrate 
    ```

5.  **Run the Server:**
    ```bash
    python manage.py runserver
    ```

The application should now be running at `http://127.0.0.1:8000/`.
