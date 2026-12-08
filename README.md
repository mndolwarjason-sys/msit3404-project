Part 1: Flask Backend Application

Objective: Create a Python Flask application that displays a webpage containing a JPG image.
Developed a Python Flask backend with an HTML template and image directory.
Configured the application to display a JPG image.
Installed Flask in a Python virtual environment.
Ran and verified the application locally at port 5000.
Verification: A successful test should show the Flask webpage and the JPG image in the browser.


Part 2: Docker Containerization

Created a Dockerfile using Python 3.10 slim to containerize the Flask backend.
Installed Flask dependencies and copied the application files into the image.
Built and ran the backend image, exposing Flask on port 5001 of the host.
Verified that the frontend and backend containers ran at the same time.
Tagged and pushed the backend image to Docker Hub for deployment.



Part 3: Minikube and Kubernetes 

The project instructions specified Minikube as the local Kubernetes environment. However, Minikube could not successfully initialize its Kubernetes API server on my environment.

To complete the project, I used Docker Desktop Kubernetes as an alternative local Kubernetes environment. I verified that the Kubernetes node was ready and deployed the backend with three replicas and the frontend with four replicas.

This environment change allowed me to complete the Kubernetes deployment and connectivity requirements while still aiming to complete the project's original objectives.



