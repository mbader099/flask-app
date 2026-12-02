# flask-app

A small Flask app I used to practice the container build and push flow with Jenkins.
The app itself just returns a hello message on port 5000. The point was the pipeline.

## What's here

- `app.py`: the Flask app
- `Dockerfile`: builds it on `python:3.9-slim` and runs it on port 5000
- `Jenkinsfile`: checks out the repo, builds the image, logs in to Docker Hub and pushes `mbader02/flask-app`

## Run it locally

```bash
docker build -t flask-app .
docker run -p 5000:5000 flask-app
curl http://localhost:5000
```

## Jenkins setup

The pipeline needs a Docker Hub username/password credential in Jenkins with the ID
`dockerhub-credentials-id`, and Docker installed on the agent. The login uses
`--password-stdin` so the password never shows up in the build log.
