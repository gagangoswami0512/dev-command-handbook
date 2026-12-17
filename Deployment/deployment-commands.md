# 🚀 Deployment Commands & Guide

A practical reference for deploying Python, Machine Learning, FastAPI, and Streamlit applications.

## 1. What is Deployment?

Deployment means making an application available outside your local development environment so that other users can access it.

Common deployment options:

- Docker containers
- Virtual private servers (VPS)
- Cloud platforms
- Platform-as-a-Service (PaaS)

## 2. Prepare a Python Project

Install project dependencies:

```bash
pip install -r requirements.txt
```

Generate a requirements file:

```bash
pip freeze > requirements.txt
```

Test your application locally before deployment.

For FastAPI:

```bash
uvicorn main:app --reload
```

For Streamlit:

```bash
streamlit run app.py
```

## 3. Environment Variables

Environment variables store configuration separately from application code.

Set a variable in Linux/WSL:

```bash
export API_KEY="your-api-key"
export PORT=8000
```

View a variable:

```bash
echo $PORT
```

Access it in Python:

```python
import os

api_key = os.getenv("API_KEY")
port = os.getenv("PORT", "8000")
```

Remove a variable:

```bash
unset API_KEY
```

For local development, use a `.env` file:

```text
API_KEY=your-api-key
PORT=8000
```

Install dotenv:

```bash
pip install python-dotenv
```

Load variables:

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("API_KEY")
```

Never commit `.env` files containing secrets to GitHub.

Add this to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

You can provide a safe `.env.example` containing placeholder values.

## 4. Docker Deployment

Build a Docker image:

```bash
docker build -t my-app .
```

List images:

```bash
docker images
```

Run a container:

```bash
docker run -d -p 8000:8000 --name my-container my-app
```

Check running containers:

```bash
docker ps
```

View logs:

```bash
docker logs my-container
```

Stop a container:

```bash
docker stop my-container
```

Remove a container:

```bash
docker rm my-container
```

## 5. Push Docker Images to Docker Hub

Log in:

```bash
docker login
```

Tag an image:

```bash
docker tag my-app username/my-app:latest
```

Push the image:

```bash
docker push username/my-app:latest
```

Pull the image on another machine:

```bash
docker pull username/my-app:latest
```

Run the downloaded image:

```bash
docker run -d -p 8000:8000 username/my-app:latest
```

Replace `username` with your Docker Hub username.

## 6. Deploy FastAPI

A production-style Uvicorn command:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Using an environment variable for the port:

```bash
uvicorn main:app --host 0.0.0.0 --port ${PORT:-8000}
```

Important:

- Use `--host 0.0.0.0` inside containers.
- Avoid `--reload` in production.
- Configure environment variables through your hosting platform.
- Configure a suitable number of workers based on your application and resources.

## 7. Deploy Streamlit

Run Streamlit so it accepts external connections:

```bash
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

Run on a custom port:

```bash
streamlit run app.py --server.port 8080
```

A basic `.streamlit/config.toml`:

```toml
[server]
headless = true
address = "0.0.0.0"
port = 8501
```

## 8. Deploy Using Docker Compose

Start all services:

```bash
docker compose up -d
```

Build and start:

```bash
docker compose up -d --build
```

Check services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop and remove services:

```bash
docker compose down
```

## 9. Cloud Deployment Platforms

Common platforms for deploying applications:

| Platform | Common use |
|---|---|
| Render | Web services and APIs |
| Railway | Applications and databases |
| Hugging Face Spaces | ML and AI demos |
| Streamlit Community Cloud | Streamlit applications |
| AWS | Cloud infrastructure and services |
| Google Cloud | Cloud applications and infrastructure |
| Azure | Cloud hosting and services |
| DigitalOcean | VPS and cloud applications |

Platform features, pricing, free tiers, and deployment procedures can change. Check the provider's current documentation before deploying.

## 10. Git Commands Before Deployment

Check repository status:

```bash
git status
```

Add changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Prepare application for deployment"
```

Push:

```bash
git push origin main
```

Check the current branch:

```bash
git branch --show-current
```

## 11. Check Application Availability

Test a FastAPI endpoint:

```bash
curl http://localhost:8000/
```

Test a specific endpoint:

```bash
curl http://localhost:8000/docs
```

Send a POST request with JSON:

```bash
curl -X POST http://localhost:8000/predict \
-H "Content-Type: application/json" \
-d '{"feature1": 10, "feature2": 20}'
```

Check whether a port is listening:

```bash
ss -tulnp
```

Check the response headers:

```bash
curl -I http://localhost:8000/
```

## 12. Common Deployment Problems

| Problem | Possible solution |
|---|---|
| Application not accessible | Check host binding and port configuration |
| Container exits immediately | Inspect container logs |
| Missing Python package | Update `requirements.txt` |
| Environment variable missing | Configure it on the hosting platform |
| Port already in use | Choose another port |
| API works locally but not remotely | Check networking, firewall, and host binding |
| Docker image is too large | Use a suitable slim base image and `.dockerignore` |
| Model file not found | Ensure the model is included or downloaded during deployment |

## 13. Pre-Deployment Checklist

- [ ] Test the application locally.
- [ ] Verify all dependencies.
- [ ] Create or update `requirements.txt`.
- [ ] Remove hardcoded secrets.
- [ ] Configure environment variables.
- [ ] Verify Dockerfile and `.dockerignore`.
- [ ] Test the Docker image locally.
- [ ] Check application logs.
- [ ] Verify API endpoints.
- [ ] Confirm the application is accessible externally.
- [ ] Add deployment instructions to README.

## Best Practices

- Keep secrets out of source code and Docker images.
- Use environment variables for configuration.
- Use production settings rather than development settings.
- Keep Docker images reasonably small.
- Monitor application logs and errors.
- Test deployments before sharing the application.
- Document the deployment process in your README.
