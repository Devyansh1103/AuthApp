# Flask Auth App

A simple Flask application with user registration, login, and dashboard.

## Local Development

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Run the app:
   ```
   python app.py
   ```

3. Open http://127.0.0.1:5000 in your browser.

## Deployment

### Using Docker

1. Build the image:
   ```
   docker build -t flask-auth-app .
   ```

2. Run the container:
   ```
   docker run -p 5000:5000 flask-auth-app
   ```

### Deploy to Render

1. Push your code to a GitHub repository.
2. Go to [Render](https://render.com) and sign up/login.
3. Click "New" > "Web Service".
4. Connect your GitHub repo.
5. Configure the service:
   - **Name**: flask-auth-app (or your choice)
   - **Environment**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python app.py`
6. Add environment variable: `SECRET_KEY` with a random secret string.
7. Click "Create Web Service".

Your app will be deployed and accessible at the provided URL.

### Deploy to Heroku

1. Add a `Procfile` with:
   ```
   web: python app.py
   ```

2. Push to Heroku Git repo.