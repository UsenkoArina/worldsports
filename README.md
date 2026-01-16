# WorldSports — Sports Articles Information System

## Description
WorldSports is a Django-based web information system focused on sports news and articles.
The platform allows users to browse, search, and interact with sports-related content in an organized and user-friendly way.

The system includes user authentication, article search and sorting, commenting, liking, and a personalized user profile with saved content.

## Features
- User registration and authentication
- Sports articles management
- Article search system
- Article sorting and filtering
- Like system for articles
- Comment system (registered users only)
- Save articles to personal profile
- User profile sidebar with:
  - Saved articles
  - Liked articles
  - Articles commented by the user
- Responsive and structured UI

## Tech Stack
- Python
- Django
- HTML / CSS
- Bootstrap
- SQLite
- AWS S3 (media storage)
- CKEditor

## User Roles
### Guest Users
- View articles
- Browse categories
- Use search and sorting

### Registered Users
- Create and manage personal account
- Like articles
- Comment on articles
- Save articles to personal collection
- View personalized sidebar in profile

## Project Structure
- Modular Django apps
- Secure configuration using environment variables
- Media files stored via AWS S3
- Clean separation of backend and frontend logic

## Testing
Automated unit and view tests were implemented using Django TestCase.

Test coverage includes:
- Article and category models
- Article index view
- Authentication views (sign-in, registration)
- User login logic and redirects
- Comment creation functionality

Tests can be executed using Django's test runner.

```bash
python manage.py test
```

## Screenshots
> Screenshots are available in the `/screenshots` directory.

## Setup Instructions
1. Clone the repository
2. Create a `.env` file with required environment variables
3. Install dependencies:
```bash
pip install -r requirements.txt
