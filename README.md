# 📚 Bibliothèque en Ligne (Online Library)

A Django-based online library management system.

## 🎯 Features

- Book catalog management
- User authentication
- Borrowing system
- Search functionality
- Admin panel

## 🛠️ Technologies

- **Backend:** Django
- **Database:** PostgreSQL (via Docker)
- **Deployment:** Docker & Docker Compose

## 🚀 Quick Start

### Using Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/biso1991/bibliotheque-en-ligne.git
cd bibliotheque-en-ligne

# Start with Docker Compose
docker-compose up -d

# Run migrations
docker-compose exec web python manage.py migrate

# Create superuser
docker-compose exec web python manage.py createsuperuser

# Access the application
# http://localhost:8000
```

### Manual Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver
```

## 📁 Project Structure

```
bibliothèque_en_ligne/
├── bib_ln/              # Main app
├── projectbib/          # Project settings
├── docker-compose.yml   # Docker configuration
├── Dockerfile           # Docker image
├── requirements.txt     # Python dependencies
├── manage.py           # Django management script
└── makefile            # Make commands
```

## 🔧 Configuration

Environment variables (create `.env` file):

```
DEBUG=True
SECRET_KEY=your-secret-key
DATABASE_URL=postgresql://user:password@localhost:5432/library
```

## 📝 License

MIT License

## 👤 Author

Bilel Nasri (@biso1991)
