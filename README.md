# AI-Integrated DevOps Platform -- For Vice City Game Server (Simulation)

A hands-on DevOps project that demonstrates how to build, test, package,
publish, approve, and deploy a FastAPI application using Jenkins,
Docker, GitHub, and AWS EC2.

> **Project status:** CI/CD pipeline successfully completed a deployment.
> The application health endpoint was verified successfully.
> Currently integrating an AI-powered agent into the CI/CD pipeline to analyse build and deployment failures, investigate logs, identify potential root causes, and recommend troubleshooting actions. 

------------------------------------------------------------------------

## 1. Project overview

The project is a small FastAPI application that simulates a Vice City
game server. It manages player records and stores them in SQLite.

### Application endpoints

  Method     Endpoint                 Purpose
  ---------- ------------------------ --------------------------
  `GET`      `/health`                Check application health
  `POST`     `/players`               Create a player
  `GET`      `/players`               List players
  `GET`      `/players/{player_id}`   Get one player
  `PUT`      `/players/{player_id}`   Update player status
  `DELETE`   `/players/{player_id}`   Delete a player

The health endpoint returns a response similar to:

``` json
{
  "status": "healthy",
  "application": "Vice City Game Server"
}
```

### Technology used

-   **Python 3.12** -- application programming language
-   **FastAPI** -- Python web framework
-   **SQLite** -- database for player records
-   **Pytest** -- automated testing
-   **Docker** -- packages the application into a container image
-   **Docker Hub** -- stores the published image
-   **Jenkins** -- automates CI/CD
-   **Git and GitHub** -- source-code version control and webhook
    trigger
-   **AWS EC2** -- virtual machine hosting Jenkins and the application

------------------------------------------------------------------------

## 2. Architecture and workflow

``` text
Developer
   |
   | git push
   v
GitHub repository
   |
   | GitHub webhook
   v
Jenkins on AWS EC2
   |
   +--> Checkout source code
   |
   +--> Verify Python and Docker
   |
   +--> Install dependencies
   |
   +--> Run Pytest tests
   |
   +--> Build Docker image
   |
   +--> Push image to Docker Hub
   |
   +--> Wait for manual deployment approval
   |
   +--> Pull approved image
   |
   +--> Replace running application container
   |
   v
Vice City API on EC2 :8000
```

### Jenkins pipeline stages

1.  **Checkout** -- downloads the source code from GitHub.
2.  **Verify Tools** -- checks that Python and Docker are available.
3.  **Install Dependencies** -- installs packages from
    `requirements.txt`.
4.  **Run Automated Tests** -- executes the Pytest test suite.
5.  **Build Docker Image** -- creates an image tagged with the Jenkins
    build number and `latest`.
6.  **Push to Docker Hub** -- authenticates and uploads the image.
7.  **Approval for Deployment** -- pauses until an authorised person
    approves.
8.  **Deploy to EC2** -- pulls the selected image and starts the
    application container.

------------------------------------------------------------------------

## 3. Repository structure

The main project files are:

``` text
ai-devops-platform/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── requirements.txt
├── README.md
├── Dockerfile
├── Dockerfile.agent
└── Jenkinsfile
```

Other local files, such as `.gitignore` and `.dockerignore`, may also be
present.

### Important files

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `app/main.py`                       FastAPI application and SQLite
                                      operations

  `tests/test_main.py`                Automated application tests

  `requirements.txt`                  Python package dependencies

  `Dockerfile`                        Builds the application image

  `Dockerfile.agent`                  Builds the Jenkins agent image
                                      containing Python and Docker CLI

  `Jenkinsfile`                       Defines the CI/CD pipeline

  `.dockerignore`                     Excludes unnecessary files from the
                                      Docker build context

  `.gitignore`                        Excludes files from Git tracking
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Problems encountered and how they were solved

This section records the main issues encountered during the project,
their causes, and the commands or configuration changes used to resolve
them.

### Problem 1 -- GitHub webhook could not connect to Jenkins

**Symptom**

GitHub webhook delivery reported:

``` text
We couldn't deliver this payload: failed to connect to host
```

**Cause**

The EC2 Security Group allowed inbound traffic to Jenkins port `8080`
only from the developer's IP address. GitHub's webhook servers could not
connect from outside that IP range.

**What fixed it**

The inbound rule was changed during testing to allow the webhook request
to reach Jenkins. After that, GitHub successfully triggered the
pipeline.

**Where to check**

AWS Console → EC2 → Security Groups → Inbound rules.

**Security note**

Do not leave Jenkins administration port `8080` open to `0.0.0.0/0`.
Jenkins is a sensitive administrative service. Restrict access to
trusted IP addresses and use a properly secured webhook ingress method,
such as a stable, authenticated tunnel or reverse proxy. Configure
webhook secrets where supported.

------------------------------------------------------------------------

### Problem 2 -- Jenkins pipeline could not find the Docker command

**Symptom**

The deployment stage failed with an error similar to:

``` text
docker: not found
```

**Cause**

The pipeline was running inside a Python container agent. That image had
Python but did not include the Docker CLI. Mounting the Docker socket
alone does not install the Docker command-line client.

**What fixed it**

A custom Jenkins agent image was created using `Dockerfile.agent`. It
installs the Docker CLI while retaining the Python environment needed to
test the application.

Example `Dockerfile.agent`:

``` dockerfile
FROM python:3.12-slim

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        gnupg && \
    install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg \
        -o /etc/apt/keyrings/docker.asc && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
        > /etc/apt/sources.list.d/docker.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends docker-ce-cli && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
```

**Build the agent image on EC2**

``` bash
cd /home/ubuntu

sudo docker build --no-cache \
  -t python-docker-agent:latest \
  -f Dockerfile.agent .
```

**Verify that Docker CLI is installed**

``` bash
sudo docker run --rm \
  python-docker-agent:latest \
  docker --version
```

**Verify that the agent can communicate with the EC2 Docker daemon**

``` bash
sudo docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  python-docker-agent:latest \
  docker ps
```

The `docker ps` command should list containers managed by the EC2 host
Docker daemon.

**Jenkinsfile agent configuration**

``` groovy
agent {
    docker {
        image 'python-docker-agent:latest'
        args '-u root:root -v /var/run/docker.sock:/var/run/docker.sock'
    }
}
```

------------------------------------------------------------------------

### Problem 3 -- Jenkins could not access the Docker daemon

**Concept**

The Docker CLI is the client. The Docker daemon is the background
service that builds and runs containers. The Docker socket is the
communication channel between them.

In this project, Jenkins ran inside a container, while the Docker daemon
ran on the EC2 host.

**Configuration used**

``` bash
-v /var/run/docker.sock:/var/run/docker.sock
```

This mounted the host's Docker socket into the Jenkins agent container.

**Verification**

``` bash
sudo docker exec jenkins docker ps
```

This verified that the Docker CLI inside the Jenkins container could
communicate with the host Docker daemon.

**Important security warning**

Access to `/var/run/docker.sock` gives a container powerful control over
the host's Docker environment and can effectively provide root-level
control of the EC2 machine. This was used for a restricted learning lab.
Production environments should use stronger isolation and carefully
controlled build agents.

------------------------------------------------------------------------

### Problem 4 -- Application data could be lost when a container was replaced

**Problem**

A container's writable filesystem is not a reliable place for important
data. Replacing a container during deployment can remove data stored
only inside that container.

**What fixed it**

The SQLite database was stored in a Docker named volume.

The application uses a data directory:

``` python
BASE_DIR = Path(__file__).resolve().parent.parent
DATABASE_DIR = BASE_DIR / "data"
DATABASE_DIR.mkdir(exist_ok=True)
DATABASE_PATH = DATABASE_DIR / "players.db"
```

The deployment command mounts the persistent volume:

``` bash
-v vice-city-data:/app/data
```

The application writes its database to `/app/data/players.db`, while
Docker stores the volume data separately from the container.

**Useful commands**

``` bash
# List Docker volumes
sudo docker volume ls

# Inspect the volume
sudo docker volume inspect vice-city-data

# Check the application container
sudo docker inspect vice-city-api
```

**Important**

Do not remove the `vice-city-data` volume if you want to preserve player
records. Removing or terminating the EC2 instance can also affect data
depending on the attached storage and deletion settings. Back up
important data.

------------------------------------------------------------------------

### Problem 5 -- Application website could not be reached

**Symptom**

The browser showed:

``` text
This site can't be reached
```

for the health endpoint:

``` text
http://<EC2-PUBLIC-IP>:8000/health
```

**Possible causes checked**

-   The application container might not be running.
-   The application might not be listening on port `8000`.
-   The container might not publish port `8000`.
-   The EC2 Security Group might block inbound TCP traffic on port
    `8000`.
-   The EC2 public IP might have changed.

**Commands used on EC2**

``` bash
# Show running and stopped containers
sudo docker ps -a

# Read application container logs
sudo docker logs vice-city-api

# Test the application from inside EC2
curl -v http://localhost:8000/health
```

**Expected Docker port mapping**

``` text
0.0.0.0:8000->8000/tcp
```

**AWS configuration**

The EC2 Security Group needs an inbound TCP rule for port `8000`,
preferably restricted to the developer's public IP for testing.

**Final verification**

Open:

``` text
http://<EC2-PUBLIC-IP>:8000/health
```

The endpoint returned the expected healthy response after connectivity
was corrected.

------------------------------------------------------------------------

### Problem 6 -- Restarting or stopping EC2 affected application availability

**Problem**

When an EC2 instance stops, its containers stop too. Containers
configured without a restart policy do not automatically start again
when Docker starts.

**What fixed it**

The application deployment uses:

``` bash
--restart unless-stopped
```

For example:

``` bash
sudo docker run -d \
  --name vice-city-api \
  --restart unless-stopped \
  -p 8000:8000 \
  -v vice-city-data:/app/data \
  dima261102/vice-city-api:<BUILD_NUMBER>
```

**Useful commands**

``` bash
# Start an existing container
sudo docker start vice-city-api

# Stop a container
sudo docker stop vice-city-api

# Inspect its restart policy
sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' vice-city-api
```

A restart policy helps Docker restart a container when the Docker
service or host starts. It does not protect against every possible
infrastructure failure.

------------------------------------------------------------------------

### Problem 7 -- Restart from an older Jenkins build used an older pipeline definition

**Symptom**

A restarted pipeline stage used the older Python agent and again
encountered the Docker CLI problem.

**Cause**

Restarting from a previous build can reuse the pipeline definition
associated with that earlier run. The old build did not use the newly
created custom agent configuration.

**What fixed it**

A new pipeline build was started from the latest commit containing the
updated `Jenkinsfile`.

**Useful Git commands**

``` bash
git status
git add Jenkinsfile Dockerfile.agent
git commit -m "Add custom Python Docker agent for Jenkins pipeline"
git push origin master
```

Then run a fresh build in Jenkins rather than restarting an older build
at a stage.

------------------------------------------------------------------------

## 5. Important commands reference

Commands are grouped by where they should be run.

### A. Local machine -- WSL or terminal

Run these commands from the project repository directory:

``` bash
# Move into the project
cd ~/ai-devops-platform/ai-devops-platform

# Check working-tree changes
git status

# Review changes
git diff

# Check whitespace errors
git diff --check

# Stage files
git add .

# Commit changes
git commit -m "Describe the change"

# Push to GitHub
git push origin master

# Run tests locally
python -m pytest -v
```

### B. EC2 machine -- SSH session

Run these commands after connecting to the Ubuntu EC2 instance:

``` bash
# List running containers
sudo docker ps

# List all containers, including stopped ones
sudo docker ps -a

# Show container logs
sudo docker logs vice-city-api

# Follow logs live
sudo docker logs -f vice-city-api

# Check Docker images
sudo docker images

# Check Docker volumes
sudo docker volume ls

# Check Docker version
sudo docker --version

# Check the API locally on EC2
curl http://localhost:8000/health

# Check the Jenkins container
sudo docker logs jenkins
```

### C. Docker image operations

``` bash
# Build an application image
sudo docker build -t vice-city-api:local .

# Run an image
sudo docker run -d \
  --name vice-city-api-test \
  -p 8000:8000 \
  vice-city-api:local

# Pull an image
sudo docker pull dima261102/vice-city-api:latest

# Stop a container
sudo docker stop vice-city-api

# Remove a container
sudo docker rm vice-city-api

# Remove an image (only if no longer needed)
sudo docker rmi vice-city-api:local
```

Be careful when removing containers, images, and volumes. Do not remove
the persistent application volume when you intend to preserve the
database.

------------------------------------------------------------------------

## 6. Jenkins configuration reference

### Agent image

The pipeline uses:

``` text
python-docker-agent:latest
```

It contains Python and the Docker CLI.

### Environment variable

``` groovy
environment {
    DOCKER_IMAGE = 'dima261102/vice-city-api'
}
```

### Docker Hub credentials

The Jenkins credential ID used by the pipeline is:

``` text
dockerhub-credentials
```

It is configured as a Jenkins username/password credential. The password
value should be a Docker Hub access token, not a password written
directly into the `Jenkinsfile`.

### Image tags

The pipeline publishes two tags:

``` text
dima261102/vice-city-api:<BUILD_NUMBER>
dima261102/vice-city-api:latest
```

The build-number tag identifies a particular pipeline build and makes it
possible to deploy a specific version.

### Deployment command used by the pipeline

``` bash
docker pull "$DOCKER_IMAGE:$BUILD_NUMBER"

docker stop vice-city-api || true
docker rm vice-city-api || true

docker run -d \
  --name vice-city-api \
  --restart unless-stopped \
  -p 8000:8000 \
  -v vice-city-data:/app/data \
  "$DOCKER_IMAGE:$BUILD_NUMBER"
```

The `|| true` allows the script to continue if the old container does
not exist or is already stopped.

------------------------------------------------------------------------

## 7. Key DevOps terms

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  **CI -- Continuous Integration**    Automatically checks code changes,
                                      usually by building and testing
                                      them.

  **CD -- Continuous                  Automates preparing or releasing
  Delivery/Deployment**               tested software. This project uses
                                      a manual approval before
                                      deployment.

  **Pipeline**                        A sequence of automated stages that
                                      perform a delivery workflow.

  **Webhook**                         An HTTP notification sent by GitHub
                                      to Jenkins when an event, such as a
                                      push, happens.

  **Docker image**                    A packaged template containing the
                                      application and its runtime
                                      requirements.

  **Container**                       A running instance created from a
                                      Docker image.

  **Docker daemon**                   The background Docker service that
                                      builds and manages containers.

  **Docker CLI**                      The command-line client used to
                                      send instructions to Docker.

  **Docker socket**                   A communication endpoint used by
                                      the Docker CLI to talk to the
                                      daemon.

  **Docker volume**                   Storage managed by Docker that can
                                      persist data beyond a container's
                                      lifetime.

  **Build number**                    Jenkins' identifier for a
                                      particular pipeline run.

  **Agent**                           The environment where Jenkins runs
                                      pipeline steps.

  **Security Group**                  An AWS virtual firewall controlling
                                      network traffic to and from an EC2
                                      instance.

  **Health check**                    A request used to confirm that an
                                      application is responding.

  **Rollback**                        Returning to a previously working
                                      application version.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Successful pipeline result

The successful Jenkins run completed these activities:

-   Checked out the application source code from GitHub.
-   Verified Python and Docker were available in the agent.
-   Installed the Python dependencies.
-   Ran the automated test suite: **8 tests passed**.
-   Built the Docker image with a Jenkins build-number tag and `latest`.
-   Pushed the image to Docker Hub.
-   Waited for manual deployment approval.
-   Pulled the approved image on EC2.
-   Replaced the old application container.
-   Started the new container with the persistent SQLite volume.
-   Completed the pipeline with `Finished: SUCCESS`.
-   Verified the application health endpoint.

Example health-check command:

``` bash
curl http://localhost:8000/health
```

Public URL format:

``` text
http://<EC2-PUBLIC-IP>:8000/health
```

The EC2 public IP can change after stopping and starting an instance
unless an Elastic IP is assigned.

------------------------------------------------------------------------

## 9. Security and operational lessons

This project is a learning lab, not yet a production-hardened
deployment.

Before using a similar design in production:

1.  Restrict SSH and Jenkins access to trusted networks or IP addresses.
2.  Do not expose Jenkins port `8080` publicly without appropriate
    protection.
3.  Use HTTPS for user-facing application traffic.
4.  Protect GitHub webhooks with a secret and secure ingress.
5.  Avoid giving general-purpose Jenkins jobs unrestricted access to the
    host Docker socket.
6.  Store secrets in Jenkins Credentials, never in source code.
7.  Back up the SQLite database and test restoring it.
8.  Add monitoring, alerting, resource limits, and a deployment rollback
    strategy.
9.  Consider a managed database rather than SQLite if the application
    grows or needs concurrent production workloads.

------------------------------------------------------------------------

## 10. Next improvements

Possible next stages for this project:

-   Add Prometheus metrics and Grafana dashboards.
-   Monitor EC2 CPU, memory, disk, and application health.
-   Add structured application logs.
-   Add deployment verification and automatic rollback.
-   Add a reverse proxy and HTTPS.
-   Add vulnerability scanning for Docker images.
-   Introduce Kubernetes after the Docker-based workflow is well
    understood.
-   Explore an AI-assisted incident investigation component.

------------------------------------------------------------------------

## 11. Final summary

This project demonstrates a complete beginner-friendly CI/CD workflow:

1.  Code is stored in GitHub.
2.  A GitHub webhook notifies Jenkins after a push.
3.  Jenkins installs dependencies and runs automated tests.
4.  Jenkins builds and pushes a Docker image.
5.  A human approves the deployment.
6.  Jenkins deploys the selected image to EC2.
7.  Docker volume storage preserves application data.
8.  The health endpoint confirms that the application is responding.

The most important troubleshooting lesson is to isolate the problem one
layer at a time: check the application, container, Docker daemon, EC2
networking, and then the external connection.
