MSIT3404 DevOps Project

Student: Jason Mndolwa  
Course: MSIT3404  

1. Project Overview

This project demonstrates how to deploy frontend and backend applications using Kubernetes. It covers deployment creation, replica management, pod labels, Kubernetes Services, endpoint verification, and application connectivity testing.

2. Methods Used

- Docker and Docker images
- Kubernetes
- Docker Desktop Kubernetes
- `kubectl`
- NGINX frontend web server
- Git and GitHub

3. Development Environment

The project was developed on macOS using Docker Desktop.

Minikube was initially attempted but could not successfully initialize its Kubernetes API server. Docker Desktop Kubernetes was therefore used as an alternative local Kubernetes environment.

4. Application Deployments

The backend deployment was configured with three replicas using the msit3404-backend:latest image.
The frontend deployment was configured with four replicas using the jmndolwa25/msit3404-frontend:latest image.
Both deployments were verified using kubectl. 

5. Frontend Test

The frontend was also accessed through a browser at:

http://localhost:8080

6. Files in This Repository

The repository should contain the relevant project files, including:

- Application source code
- Backend and frontend Dockerfiles, if provided
- `node.yaml`
- This `README.md`
- Project report and relevant screenshots also submitted via canvas

7. Conclusion

This project demonstrates Kubernetes deployment management, scaling applications through replicas, applying pod labels, configuring a NodePort Service, inspecting Service endpoints, and testing frontend connectivity.

Docker Desktop Kubernetes provided a working alternative after Minikube failed to initialize its API server. The backend and frontend deployments were verified, and the frontend returned an HTTP 200 response through port forwarding.



