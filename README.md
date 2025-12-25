# Django Todo Application

A simple and efficient Todo application built with Django.

## Features

- Create, read, update, and delete tasks
- Task categorization
- Clean and responsive user interface
- SQLite database for easy setup

## Prerequisites

Before you begin, ensure you have the following installed:
- Python 3.8 or higher
- pip (Python package installer)

## Project Setup

### Using UV Package Manager

1. **Install UV**
   ```bash
   pip install uv
   ```

2. **Create virtual environment with UV**
   ```bash
   uv venv
   ```

3. **Activate the virtual environment**
   - On Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - On Linux/Mac:
     ```bash
     source .venv/bin/activate
     ```

4. **Install Django with UV**
   ```bash
   uv add django
   ```

## Database Setup

1. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```

2. **Create a superuser (optional, for admin access)**
   ```bash
   python manage.py createsuperuser
   ```
   Follow the prompts to create your admin account.

## Running the Application

1. **Start the development server**
   ```bash
   python manage.py runserver
   ```

2. **Access the application**
   - Open your web browser and navigate to: `http://127.0.0.1:8000/`
   - Admin panel: `http://127.0.0.1:8000/admin/`

3. **Run on a custom port (optional)**
   ```bash
   python manage.py runserver 8080
   ```

## Project Structure

```
todo/
├── config/              # Main project configuration
│   ├── settings.py      # Django settings
│   ├── urls.py          # URL routing
│   ├── wsgi.py          # WSGI configuration
│   └── asgi.py          # ASGI configuration
├── tasks/               # Tasks app
│   ├── models.py        # Database models
│   ├── views.py         # View logic
│   ├── urls.py          # App-specific URLs
│   ├── admin.py         # Admin configuration
│   ├── templates/       # HTML templates
│   └── migrations/      # Database migrations
├── db.sqlite3           # SQLite database
├── manage.py            # Django management script
└── README.md            # This file
```

## Common Commands

### Development
```bash
# Run development server
python manage.py runserver

# Create new migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Open Django shell
python manage.py shell
```

### Admin
```bash
# Create superuser
python manage.py createsuperuser

# Change user password
python manage.py changepassword username
```

## Troubleshooting

### Port already in use
If port 8000 is already in use, run the server on a different port:
```bash
python manage.py runserver 8080
```

### Migration issues
If you encounter migration errors, try:
```bash
python manage.py migrate --run-syncdb
```

### Database reset
To reset the database (WARNING: This will delete all data):
```bash
python manage.py flush
```

## Additional Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [Django Tutorial](https://docs.djangoproject.com/en/stable/intro/tutorial01/)

## License

This project is open source and available for educational purposes.

## Contributing

Feel free to fork this project and submit pull requests for any improvements.
