# Netflix Clone - Setup Instructions

## Prerequisites

- Python 3.8+
- Node.js 14+
- PostgreSQL (for production)
- SQLite (for development - built-in)

## Backend Setup

### 1. Navigate to Backend Directory
```bash
cd netflix-clone/backend
```

### 2. Create Virtual Environment
```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Setup Environment Variables
```bash
cp .env.example .env
```

Edit `.env` file with your configuration:
```
FLASK_ENV=development
FLASK_DEBUG=True
SECRET_KEY=your-random-secret-key
JWT_SECRET_KEY=your-jwt-secret-key
DATABASE_URL=sqlite:///netflix_clone.db  # For development
```

### 5. Initialize Database
```bash
flask db init
flask db migrate
flask db upgrade

# Or using the custom command:
python run.py init_db
python run.py seed_db
```

### 6. Run Flask Server
```bash
python run.py
```

Server will be running at `http://localhost:5000`

---

## Frontend Setup

### 1. Navigate to Frontend Directory
```bash
cd netflix-clone/frontend
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Setup Environment Variables
```bash
cp .env.example .env
```

Default configuration:
```
REACT_APP_API_URL=http://localhost:5000
REACT_APP_API_BASE_PATH=/api
```

### 4. Run React Development Server
```bash
npm start
```

Application will be running at `http://localhost:3000`

---

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `POST /api/auth/refresh` - Refresh access token

### Content
- `GET /api/content` - Get all content (with pagination)
- `GET /api/content/<id>` - Get content by ID
- `GET /api/content/search?q=<query>` - Search content
- `GET /api/content/genre/<genre_name>` - Get content by genre
- `GET /api/content/genres` - Get all genres
- `POST /api/content` - Create content (admin)
- `PUT /api/content/<id>` - Update content (admin)
- `DELETE /api/content/<id>` - Delete content (admin)

### User
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile
- `GET /api/user/watchlist` - Get user watchlist
- `POST /api/user/watchlist` - Add to watchlist
- `DELETE /api/user/watchlist/<id>` - Remove from watchlist
- `PUT /api/user/watchlist/<id>/progress` - Update watch progress
- `GET /api/user/ratings` - Get user ratings
- `POST /api/user/ratings` - Rate content
- `DELETE /api/user/ratings/<id>` - Delete rating

---

## Testing the Application

### 1. Create a Test User
- Navigate to `http://localhost:3000/signup`
- Fill in the registration form
- Click "Sign Up"

### 2. Login
- Go to `http://localhost:3000/login`
- Enter your credentials
- Click "Sign In"

### 3. Seed Sample Data (Backend)
```bash
# With backend running in another terminal:
flask shell
>>> from app import db
>>> from app.models import Genre, Content
>>> 
>>> # Create genres
>>> genres_list = ['Action', 'Comedy', 'Drama', 'Horror', 'Sci-Fi']
>>> for genre_name in genres_list:
>>>     db.session.add(Genre(name=genre_name))
>>> db.session.commit()
```

---

## Deployment

### Backend (Gunicorn)
```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 run:app
```

### Frontend (Build)
```bash
npm run build
# This creates an optimized production build in the `build` folder
```

---

## Troubleshooting

### Port Already in Use
```bash
# Linux/macOS - Kill process on port 5000
lsof -ti:5000 | xargs kill -9

# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Database Issues
```bash
# Reset database (development only)
rm netflix_clone.db
python run.py init_db
python run.py seed_db
```

### CORS Issues
- Ensure `CORS_ORIGINS` in backend `.env` matches your frontend URL
- Update `config.py` if needed

---

## Next Steps

1. **Implement Video Player** - Add video playback functionality
2. **Add More Features** - Recommendations, user preferences
3. **Improve UI** - Better animations and responsive design
4. **Testing** - Add unit and integration tests
5. **Deployment** - Deploy to cloud services (AWS, Heroku, etc.)

---

## Resources

- [Flask Documentation](https://flask.palletsprojects.com/)
- [React Documentation](https://react.dev/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Tailwind CSS](https://tailwindcss.com/)

---

For more help, check the main README.md or create an issue!
