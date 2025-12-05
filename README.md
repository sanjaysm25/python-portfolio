# Python Portfolio - Flask Implementation

A Flask-based portfolio website showcasing skills, experience, and projects. This is the Python/Flask version of the portfolio, featuring server-side rendering with Jinja2 templates.

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Clone this repository:**
```bash
git clone https://github.com/sanjaysm25/python-portfolio.git
cd python-portfolio
```

2. **Create a virtual environment (recommended):**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Run the application:**
```bash
python app.py
```

5. **Access the portfolio:**
Open your browser and navigate to `http://localhost:5000`

## 📁 Project Structure

```
python-portfolio/
├── app.py                 # Flask application and routes
├── requirements.txt       # Python dependencies
├── Procfile              # Heroku/Railway deployment config
├── runtime.txt           # Python version for deployment
├── templates/            # Jinja2 HTML templates
│   ├── base.html        # Base template with navbar and footer
│   ├── index.html       # Main landing page (single-page)
│   ├── about.html       # About section
│   ├── skills.html      # Skills section
│   ├── experience.html # Experience section
│   ├── projects.html    # Projects section
│   ├── education.html  # Education section
│   └── contact.html     # Contact section
└── static/
    └── style.css        # Stylesheet with all styles
```

## 🛠️ Technologies Used

- **Flask** - Python web framework
- **Jinja2** - Template engine
- **CSS3** - Custom styling with animations
- **JavaScript** - Interactive features and animations
- **HTML5** - Semantic markup

## 📝 Configuration

### Update Portfolio Data

Edit `app.py` and modify the `portfolio_data` dictionary:

```python
portfolio_data = {
    'name': 'Your Name',
    'title': 'Your Title',
    'email': 'your.email@example.com',
    # ... update other fields
}
```

### Environment Variables

For production deployment, set the JavaScript portfolio URL:

```bash
# Set the JavaScript portfolio URL for the portfolio switcher
export JS_PORTFOLIO_URL=https://your-username.github.io/sanju-portfolio
```

**Note:** If not set, it defaults to `http://localhost:5173` for local development.

### Customize Styling

Edit `static/style.css` to customize:
- Color scheme (CSS variables in `:root`)
- Animations and transitions
- Responsive breakpoints
- Component styles

## 🌐 Deployment

### Railway (Recommended - Free)

1. **Go to [Railway.app](https://railway.app)**
2. **Sign up/login with GitHub**
3. **Click "New Project" → "Deploy from GitHub repo"**
4. **Select this repository**
5. **Railway will auto-detect Python**
6. **Add Environment Variable:**
   - Name: `JS_PORTFOLIO_URL`
   - Value: `https://your-username.github.io/sanju-portfolio`
7. **Deploy automatically!**

### Render (Free Tier Available)

1. **Go to [Render.com](https://render.com)**
2. **Sign up/login with GitHub**
3. **Click "New" → "Web Service"**
4. **Connect this repository**
5. **Configure:**
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app`
   - Environment: Python 3
6. **Add Environment Variable:**
   - Key: `JS_PORTFOLIO_URL`
   - Value: `https://your-username.github.io/sanju-portfolio`
7. **Deploy!**

### Heroku

1. **Install Heroku CLI:**
```bash
# Download from heroku.com
```

2. **Login:**
```bash
heroku login
```

3. **Create app:**
```bash
heroku create your-app-name
```

4. **Set environment variables:**
```bash
heroku config:set FLASK_ENV=production
heroku config:set JS_PORTFOLIO_URL=https://your-username.github.io/sanju-portfolio
```

5. **Deploy:**
```bash
git push heroku main
```

## 🔧 Development

### Running in Development Mode

```bash
export FLASK_ENV=development
python app.py
```

### Debug Mode

Edit `app.py`:
```python
if __name__ == '__main__':
    app.run(debug=True)
```

## 📦 Dependencies

See `requirements.txt` for all dependencies:
- Flask - Web framework
- gunicorn - Production WSGI server

## 🎨 Features

- **Single-page design** with smooth scrolling
- **Portfolio switcher** in navbar
- **Responsive design** for all devices
- **Smooth animations** and transitions
- **Contact form** (frontend only - needs backend for functionality)
- **Welcome modal** for first-time visitors

## 🔗 Integration with JavaScript Portfolio

The Python portfolio can be accessed from the JavaScript portfolio via the portfolio switcher. Make sure to set the `JS_PORTFOLIO_URL` environment variable to your deployed JavaScript portfolio URL.

## 📱 Contact

- **Email**: itssanjaysm@gmail.com
- **LinkedIn**: [linkedin.com/in/sanjay-sm-484186271](https://www.linkedin.com/in/sanjay-sm-484186271/)
- **GitHub**: [github.com/sanjaysm25](https://github.com/sanjaysm25)

---

Part of the Multi-Portfolio Project by Sanjay S M
