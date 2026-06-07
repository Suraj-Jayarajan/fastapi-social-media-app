# FastAPI Social Media App

A social media application built with FastAPI that allows users to register, authenticate, and share photos and videos. The project demonstrates modern FastAPI development practices including JWT authentication, asynchronous database operations, cloud media storage, and API-driven frontend integration.

## Features

- User registration and login
- JWT-based authentication
- Photo uploads
- Video uploads
- Cloud media storage with ImageKit
- Async SQLAlchemy ORM
- User-owned content management
- Public media feed
- Streamlit frontend
- RESTful API architecture

## Tech Stack

### Backend

- FastAPI
- FastAPI Users
- SQLAlchemy (Async)
- SQLite
- Pydantic
- Uvicorn

### Storage

- ImageKit

### Frontend

- Streamlit

## Architecture

```text
Client (Streamlit)
        │
        ▼
     FastAPI
        │
        ├── Authentication (JWT)
        ├── Media Uploads
        ├── Feed APIs
        └── User Management
        │
        ▼
   SQLAlchemy ORM
        │
        ▼
     SQLite DB

Media Files
        │
        ▼
    ImageKit CDN
```

## Project Structure

```text
.
├── app/
│   ├── app.py
│   ├── db.py
│   ├── users.py
│   ├── images.py
│   └── schemas.py
├── frontend.py
├── main.py
└── requirements.txt
```

## Getting Started

### Clone Repository

```bash
git clone https://github.com/suraj-jayarajan/fastapi-social-media-app.git
cd fastapi-social-media-app
```

### Create Virtual Environment

```bash
python -m venv venv
```

Activate:

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
JWT_SECRET=your-secret-key

IMAGEKIT_PRIVATE_KEY=your-private-key
IMAGEKIT_PUBLIC_KEY=your-public-key
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your-id
```

### Run Backend

```bash
python main.py
```

or

```bash
uvicorn app.app:app --reload
```

API will be available at:

```text
http://localhost:8000
```

### Run Frontend

```bash
streamlit run frontend.py
```

Frontend will be available at:

```text
http://localhost:8501
```

## API Features

### Authentication

- Register User
- Login User
- JWT Access Tokens

### Posts

- Create Post
- Upload Image
- Upload Video
- View Feed
- Delete Own Post

## Learning Objectives

This project was built to explore:

- FastAPI fundamentals
- REST API design
- JWT authentication
- Async programming
- SQLAlchemy ORM
- File uploads
- Cloud storage integration
- Frontend-backend communication
- Full-stack Python application development

## Future Improvements

- User profiles
- Followers and following
- Likes and reactions
- Comments
- Pagination
- Search functionality
- Notifications
- Direct messaging
- Docker support
- PostgreSQL migration
- CI/CD pipeline

## Disclaimer

This project is intended for educational and portfolio purposes and is not production-ready without additional security, scalability, and operational improvements.

## License

MIT License
