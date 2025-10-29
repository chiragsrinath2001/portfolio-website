# Portfolio Website

A personal portfolio website built with Django, showcasing my projects and skills.

## Features

- Home page with personal introduction
- About page with detailed information
- Projects showcase with skills and technologies used
- Contact form for reaching out
- Responsive design
- Clean and modern UI

## Technologies Used

- Python
- Django
- HTML
- CSS
- JavaScript
- SQLite

## Setup and Installation

1. Clone the repository:
```bash
git clone https://github.com/[your-username]/portfolio-website.git
```

2. Create a virtual environment and activate it:
```bash
python -m venv env
source env/bin/activate  # On Windows use: env\Scripts\activate
```

3. Install the required packages:
```bash
pip install -r requirements.txt
```

4. Apply migrations:
```bash
python manage.py migrate
```

5. Run the development server:
```bash
python manage.py runserver
```

6. Visit http://127.0.0.1:8000/ in your browser to view the website.

## Project Structure

- `main/` - Main application directory
  - `templates/` - HTML templates
  - `static/` - CSS, JavaScript, and other static files
  - `views.py` - View functions
  - `urls.py` - URL configurations
  - `forms.py` - Form definitions

## Contributing

This is a personal portfolio project, but if you find any bugs or have suggestions for improvements, feel free to open an issue.

## License

This project is open source and available under the [MIT License](LICENSE).