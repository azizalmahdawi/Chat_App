# Real-Time Chat App

A backend real-time chat application built with **FastAPI**, **WebSockets**, and **PostgreSQL**.

The project provides user authentication, authorization, real-time messaging, and persistent message storage through a modular backend structure.

## Features

* User registration and authentication
* JWT-based authentication
* User management
* Protected API endpoints
* Real-time messaging using WebSockets
* JSON-based WebSocket communication
* Persistent message storage with PostgreSQL
* Database migrations using Alembic
* Password hashing and secure credential handling
* Support for multiple WebSocket connections per user
* Automated tests for authentication and WebSocket functionality
* Environment-based configuration using `.env`

## Tech Stack

| Technology       | Purpose                      |
| ---------------- | ---------------------------- |
| Python           | Backend programming language |
| FastAPI          | Web API framework            |
| WebSockets       | Real-time communication      |
| PostgreSQL       | Relational database          |
| SQLAlchemy       | ORM and database interaction |
| Alembic          | Database migrations          |
| Pydantic         | Data validation and schemas  |
| JWT              | Authentication               |
| Passlib / bcrypt | Password hashing             |
| Pytest           | Automated testing            |
| Uvicorn          | ASGI server                  |

## Project Structure

```text
Chat_App/
│
├── app/
│   ├── api/
│   │   └── routes/
│   │       ├── auth.py
│   │       ├── users.py
│   │       └── chat_ws.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   │
│   ├── crud/
│   │   ├── user.py
│   │   └── message.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   └── message.py
│   │
│   ├── schemas/
│   │   ├── user.py
│   │   └── ws.py
│   │
│   ├── websocket/
│   │   └── manager.py
│   │
│   ├── database.py
│   └── main.py
│
├── alembic/
│   └── ...
│
├── tests/
│   ├── test_auth.py
│   └── test_ws.py
│
├── .env.example
├── .gitignore
├── alembic.ini
├── requirements.txt
└── README.md
```

## Authentication

The application uses JWT (JSON Web Tokens) for authentication.

### Authentication Flow

1. A user creates an account through the registration endpoint.
2. The password is securely hashed before being stored.
3. The user logs in with their credentials.
4. The server validates the credentials.
5. A JWT access token is generated.
6. Protected endpoints use the token to identify and authorize the user.

## Real-Time Messaging

The chat functionality is implemented using WebSockets, allowing the client and server to maintain a persistent connection for real-time communication.

Messages are exchanged as JSON objects.

Example:

```json
{
  "to": "username",
  "body": "Hello!"
}
```

## Database

The application uses PostgreSQL for persistent data storage.

The database stores information such as:

* Users
* Messages
* Message sender
* Message recipient
* Message creation time

SQLAlchemy is used as the ORM, while Alembic handles database schema migrations.

## Configuration

Create a `.env` file based on `.env.example`.

Example:

```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/chat_db
SECRET_KEY=your-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

Do not commit your real `.env` file or secret keys to GitHub.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/azizalmahdawi/Chat_App.git
cd Chat_App
```

### 2. Create a Virtual Environment

On macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create your `.env` file:

```bash
cp .env.example .env
```

Then update the database and security settings.

### 5. Create the PostgreSQL Database

Make sure PostgreSQL is installed and running, then create a database named:

```text
chat_db
```

Update `DATABASE_URL` in your `.env` file if your PostgreSQL configuration is different.

### 6. Run Database Migrations

```bash
alembic upgrade head
```

### 7. Start the Application

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI automatically provides interactive API documentation.

### Swagger UI

```text
http://127.0.0.1:8000/docs
```

### ReDoc

```text
http://127.0.0.1:8000/redoc
```

## WebSocket Endpoint

The chat WebSocket endpoint is:

```text
/ws
```

A valid JWT token is required to establish the WebSocket connection.

The connection can then be used to send and receive real-time messages.

## Testing

The project includes automated tests using Pytest.

Run the test suite with:

```bash
pytest
```

The tests cover important application functionality including authentication and WebSocket behavior.

## Security

The project implements several security practices:

* Password hashing
* JWT authentication
* Protected user endpoints
* Environment-based secret configuration
* Input validation with Pydantic
* Generic authentication error responses

## What I Learned

Building this project helped me practice:

* Designing a modular FastAPI backend
* Building REST APIs
* Implementing JWT authentication
* Working with WebSockets
* Managing real-time connections
* Working with PostgreSQL and SQLAlchemy
* Managing database migrations with Alembic
* Validating API input with Pydantic
* Writing automated backend tests
* Organizing a backend project into separate modules
* Using Git and GitHub for version control

## Future Improvements

Potential future improvements include:

* Chat history endpoints
* Online/offline user status
* Typing indicators
* Message delivery and read status
* Notifications
* Redis-based WebSocket scaling
* Docker support
* CI/CD pipeline
* More comprehensive test coverage

## Author

**Aziza Almahdawi**

Backend project built to practice and demonstrate real-time backend development with FastAPI.
