# Netflix Clone

A full-stack Netflix clone application built with React (frontend) and Python/Flask (backend).

## Features

- User authentication (Sign up, Login, Logout)
- Browse movies and TV shows
- Search functionality
- Filter by genre and rating
- Watchlist management
- Video player with controls
- Continue watching functionality
- User ratings and reviews
- Admin dashboard for content management

## Project Structure

```
netflix-clone/
├── frontend/                 # React application
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   ├── styles/
│   │   └── App.js
│   ├── package.json
│   └── .env
├── backend/                  # Python/Flask application
│   ├── app/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── schemas/
│   │   ├── middleware/
│   │   └── __init__.py
│   ├── config.py
│   ├── requirements.txt
│   └── run.py
└── README.md
```

## Tech Stack

### Frontend
- React.js
- Redux (State Management)
- Axios (HTTP Client)
- React Router (Navigation)
- Tailwind CSS (Styling)

### Backend
- Python 3.8+
- Flask (Web Framework)
- Flask-SQLAlchemy (ORM)
- JWT (Authentication)
- PostgreSQL (Database)

## Installation

### Backend Setup

1. Navigate to backend directory:
```bash
cd netflix-clone/backend
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
```bash
cp .env.example .env
```

5. Run the server:
```bash
python run.py
```

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd netflix-clone/frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create .env file:
```bash
REACT_APP_API_URL=http://localhost:5000
```

4. Start the development server:
```bash
npm start
```

## API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token

### Content Endpoints
- `GET /api/content` - Get all movies/shows
- `GET /api/content/<id>` - Get content details
- `GET /api/content/search?q=query` - Search content
- `GET /api/content/genre/<genre>` - Get by genre

### User Endpoints
- `GET /api/user/profile` - Get user profile
- `GET /api/user/watchlist` - Get user watchlist
- `POST /api/user/watchlist` - Add to watchlist
- `DELETE /api/user/watchlist/<id>` - Remove from watchlist
- `POST /api/user/ratings` - Rate content

## License

MIT

## Author

Your Name
