Task: Automate Code Deployment Using CI/CD Pipeline

Task Overview

This task demonstrates how to automate the build, testing, and Docker image publishing process for a Node.js application using GitHub Actions and Docker.

Task Objectives

- Create a Node.js application.
- Configure automated testing.
- Implement a CI/CD workflow using GitHub Actions.
- Build a Docker image.
- Push the Docker image to Docker Hub.
- Use GitHub Secrets to store credentials securely.

Tools and Technologies

- Node.js
- JavaScript
- Git and GitHub
- GitHub Actions
- Docker
- Docker Hub
- Visual Studio Code

Implementation Steps

1. Node.js Application

Created a Node.js application using "index.js" and configured the required scripts in "package.json".

2. Testing

Created "index.test.js" and executed the tests using "npm test" to verify the application.

3. GitHub Repository

Created a GitHub repository named "nodejs-demo-app" and uploaded the application files.

4. CI/CD Workflow

Created a GitHub Actions workflow at ".github/workflows/nodejs-ci.yml".

The workflow contains two jobs:

- Build and Test: Checks out the source code, sets up Node.js, installs dependencies, and runs automated tests.
- Docker Build and Push: Authenticates with Docker Hub using GitHub Secrets, builds the Docker image, and pushes it to Docker Hub.

5. Docker Configuration

Created a Dockerfile using the "node:20-alpine" base image. Configured the working directory, installed dependencies, exposed port 3000, and defined the application startup command.

6. GitHub Secrets

Configured the following repository secrets:

- "DOCKER_USERNAME"
- "DOCKER_PASSWORD"

These credentials are used for secure authentication with Docker Hub.

CI/CD Workflow

Code Push → GitHub Actions → Build → Test → Docker Image Build → Docker Hub Push

Task Outcome

- Build and Test job completed successfully.
- Docker Build and Push job completed successfully.
- Docker image was successfully built and pushed to Docker Hub.
- The published image is available with the "latest" tag.

Docker Hub Image

Docker Hub Repository: "shravanidasarapu/nodejs-demo-app" (https://hub.docker.com/r/shravanidasarapu/nodejs-demo-app)

Image Name: "shravanidasarapu/nodejs-demo-app:latest"

Click the link above to view the Docker Hub repository and published image.

Task Screenshots

The following six screenshots document the implementation and execution of this task. All screenshots are available in the "screenshots" folder of this GitHub repository.

1. Project Folder Structure – "1. project folder structure.png"
2. GitHub Actions Workflow Code – "2. -ci-yml-1.png"
3. Dockerfile Configuration – "3. Dockerfile code.png"
4. GitHub Repository – "4. github-repo.png"
5. Successful GitHub Actions Execution – "5. actions-success.png"
6. Docker Hub Image – "6. docker-hub.png"

Conclusion

Successfully completed the task by implementing a CI/CD pipeline for a Node.js application using GitHub Actions and Docker. The workflow automates application testing, Docker image creation, and publishing the image to Docker Hub.
