# Python Flask Chat App

A real-time chat application built with Python Flask, SQLAlchemy, and standard web technologies.

![Chat Interface](screenshots/chat_app_mockup.png)

## Features

-   **User Authentication**: Secure signup and login system using JWT.
-   **Real-time Messaging**: Send and receive messages instantly.
-   **Persistent Storage**: Messages are stored in a SQLite database.
-   **Responsive Design**: Works on desktop and mobile devices.
-   **Clean UI**: Modern, intuitive interface.

## Tech Stack

-   **Backend**: Python, Flask, Flask-SQLAlchemy, Flask-JWT-Extended, Flask-Bcrypt, Flask-Cors
-   **Database**: SQLite
-   **Frontend**: HTML5, CSS3, JavaScript (Vanilla)

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/249x5a33d4/python_flask_chat_app.git
    cd python_flask_chat_app
    ```

2.  **Create a virtual environment (optional but recommended):**
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  **Start the application:**
    ```bash
    python app.py
    ```

2.  **Access the app:**
    Open your web browser and navigate to `http://127.0.0.1:5000`.

3.  **Interact:**
    -   Register a new account.
    -   Login with your credentials.
    -   Start chatting!

## Project Structure

```
├── app.py              # Main application entry point
├── config.py           # Configuration settings
├── models.py           # Database models
├── requirements.txt    # Python dependencies
├── templates/
│   └── index.html      # Frontend HTML/JS
├── instance/           # Database file location
└── screenshots/        # Project screenshots
```

## Contributing

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/YourFeature`).
3.  Commit your changes (`git commit -m 'Add some feature'`).
4.  Push to the branch (`git push origin feature/YourFeature`).
5.  Open a Pull Request.

## License

This project is licensed under the MIT License.
