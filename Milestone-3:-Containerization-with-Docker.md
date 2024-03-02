1. Containerized the web application within a dockerfile.
2. Built the Docker image using "docker build --platform linux/arm64/v8 -t my_flask_app_image .".
3. Ran A Docker container locally based of this image using "docker run -p 5000:5000 my_flask_app_image".
4. Tagged/pushed this to Dockerhub using "docker tag my_flask_app_image umi007/flask-app:latest" and "docker push umi007/flask-app:latest".
5. Verified that the image was on Dockerhub.
