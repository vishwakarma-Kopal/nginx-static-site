# Nginx Static Site

A simple static website served by Nginx in Docker.

## Quick Start

1. Install required Jenkins plugins (see below).
2. Set up Jenkins credentials for GitHub and Docker Hub.
3. Create a pipeline job using the provided Jenkinsfile.
4. Push code to your GitHub repo and watch Jenkins build and push the Docker image.
5. Run the Docker image locally:
   ```sh
   docker run -p 8080:80 sage17rebirth/nginx-static-site:latest
   ```
   Visit [http://localhost:8080](http://localhost:8080)

## Troubleshooting

- **Docker permissions:** Ensure Jenkins can access Docker (Jenkins user must be in the docker group).
- **Credentials errors:** Double-check credential IDs in Jenkins and that they match those in the Jenkinsfile.
- **Plugin issues:** Make sure all required plugins are installed and up to date.

## Required Jenkins Plugins

This project uses a Jenkinsfile that executes Docker commands via `sh` steps. Ensure your Jenkins agent has Docker installed and the `jenkins` user has permission to use it.

The following Jenkins plugins are required:

- Pipeline
- Git
- Credentials Binding
- (Optional) Blue Ocean

You can install plugins from Jenkins > Manage Jenkins > Manage Plugins.

## Steps to run the Jenkins pipeline end-to-end

1. **Clone the repository**
   - This repo contains a static website (`index.html`) and a `Dockerfile` to serve it with Nginx.

2. **Jenkins Pipeline**
   - Jenkins polls this private repo for changes.
   - On change, Jenkins:
     - Checks out the code
     - Builds the Docker image
     - Pushes the image to Docker Hub

3. **Docker Hub**
   - The image is available at: `https://hub.docker.com/r/sage17rebirth/nginx-static-site`

4. **GitHub Repo**
   - Source code: `https://github.com/SAGE-Rebirth/nginx-static-site`


## How to run locally

```sh
docker build -t nginx-static-site .
docker run -p 8080:80 nginx-static-site
```
Then visit [http://localhost:8080](http://localhost:8080)
