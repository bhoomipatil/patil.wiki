Welcome to the patil wiki!
Docker --> Docker is an operating system for containers

mkdir myapp --> Make the directory of myapp cd myapp touch Dockerfile--->To create Dockerfile

FROM alpine RUN apk add --no-cache curl CMD ["echo", "Hello from Docker!"]

cat Dockerfile

docker build -t my-alpine-app. -->Convert to image docker run my-alpine-app

Afternoon Session rm-->To remove the file

mkdir myapp && cd myapp touch dockerfile --> To create a app.py file

FROM python:3 WORKDIR /app COPY . /app RUN pip install flask CMD ["python", "app.py"]

touch app.py past in file to created app.py from flask import Flask app = Flask(name)

@app.route("/") def index(): return "Hello, Web from Docker!"

if name == "main": app.run(host="0.0.0.0")

docker build -t flask…