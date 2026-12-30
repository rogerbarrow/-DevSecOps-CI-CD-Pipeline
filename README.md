# -DevSecOps-CI-CD-Pipeline



<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/2afc94b4-d70b-42f5-8681-12f9c245da7c" />



## What is DevSecOps and why is it important?

DevSecOps stands for Development, Security, and Operations. Simply put, it's DevOps with a security mindset.

Instead of waiting until an application is ready for production to perform security checks, DevSecOps integrates security throughout the software development lifecycle.

For companies, this means identifying vulnerabilities earlier, reducing security risks, lowering remediation costs, and delivering secure applications without slowing down development.

In this hands-on lab, I'll demonstrate how security can be integrated directly into a CI/CD pipeline using automated testing, vulnerability scanning, Docker, Kubernetes, and GitOps.

The goal is simple: build fast, deploy securely, and make security everyone's responsibility.


<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/e0181644-c1a9-466e-b130-f640c612a04b" />

## DevSecOps Goes Beyond CI/CD

DevSecOps isn't just about creating a secure CI/CD pipeline — it's much more than that.

It's about applying a security mindset to everything we do as DevOps engineers. This includes securing Terraform state files, managing secrets, implementing least-privilege access, hardening Kubernetes clusters, and continuously monitoring production environments.

A secure pipeline is only one piece of the puzzle. Security should be embedded across the entire infrastructure and application lifecycle, from development to production.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/fae0ac57-ec21-495f-9c5f-d07f13378a78" />
## Step 1: Understand the Application

Before building a DevSecOps pipeline, we need to understand the application we're working with.

In a real-world environment, I would sit down with the developers to understand how the application works, its features, dependencies, and technical requirements. If that's not possible, the README file and source code are great starting points.

Here are some key things to look for:

- What does the application do?
- What technologies and frameworks are being used?
- How is the project structured?
- How do we build, test, and run the application?
- What dependencies, databases, and external services are required?
- What ports, environment variables, and secrets are needed?
- Are there any existing security concerns?

Understanding the application first helps us make better decisions when designing the CI/CD pipeline, implementing security controls, and choosing a deployment strategy.

Don't automate what you don't understand.

First, we'll clone the application repository to our local machine using the git clone command. This allows us to explore the source code, review the project structure, and understand how the application works before building our pipeline.

<img width="818" height="285" alt="image" src="https://github.com/user-attachments/assets/4def8e5b-53e9-4b29-94a3-7bacbf1f0998" />

<img width="788" height="180" alt="image" src="https://github.com/user-attachments/assets/966fa322-1c21-4d53-8d15-813e1ddf4d41" />

<img width="795" height="214" alt="image" src="https://github.com/user-attachments/assets/adc5d4ba-8457-4b70-8312-8451e1a5b0c7" />


Install Application Dependencies
This application uses TypeScript and Vite, with npm as its package manager.

Similar to how Maven manages dependencies for Java applications using a pom.xml file, npm manages JavaScript and TypeScript dependencies using a package.json file.

To install the required dependencies, run:

<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/f94639a5-3648-4d53-a473-775554fd5517" />

<img width="813" height="254" alt="image" src="https://github.com/user-attachments/assets/641fa24e-8052-452f-b96c-62b308276b8d" />

<img width="811" height="471" alt="image" src="https://github.com/user-attachments/assets/465de102-9bcb-4da7-b9b4-021c3edf75e3" />

<img width="567" height="215" alt="image" src="https://github.com/user-attachments/assets/c5d0aedd-7595-40ce-934b-1e3fcfe6f801" />

## Containerize the Application
Now that we understand how the application is built, the next step is to containerize it by creating a Dockerfile.

We'll use a multi-stage Docker build with Node.js to build the application and NGINX to serve it.

The process is straightforward:
1. Install dependencies: Use npm to install the required packages.
2. Build the application: Run npm run build to compile and bundle the application. By default, Vite generates a dist/ directory containing the production-ready static files.
3. Serve the application: Copy the contents of the dist/ directory into the NGINX web server directory.
Using a multi-stage build keeps our final Docker image smaller and reduces the attack surface by excluding unnecessary build tools and development dependencies.
<img width="817" height="481" alt="image" src="https://github.com/user-attachments/assets/4f62f518-0d42-4ced-a4fa-04042b243c76" />


<img width="869" height="382" alt="image" src="https://github.com/user-attachments/assets/b394f4eb-3a47-4ab1-84f6-49b8c26c7ed5" />

Optimizing Build Time with Docker Layer Caching
Docker layer caching allows us to reuse previously built layers instead of rebuilding everything from scratch.

In our Dockerfile, we copy package.json and package-lock.json and install the dependencies before copying the application source code.
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build
This means that if a developer changes the application code without modifying the dependency files, Docker can reuse the cached dependency layer instead of downloading all the packages again.

Why is this important? Faster builds reduce CI/CD execution time, lower compute costs, and allow developers to receive feedback and deploy changes more quickly.

This benefit depends on the build cache being available, especially when using temporary CI/CD runners.

<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/db24a9c5-2572-4b25-b122-30cacf7b9eac" />
<img width="815" height="478" alt="image" src="https://github.com/user-attachments/assets/118c99c8-ebd3-49e4-8d98-87959334038f" />
<img width="803" height="533" alt="image" src="https://github.com/user-attachments/assets/f571b273-6635-40fb-aea5-78e287ee978d" />
<img width="799" height="159" alt="image" src="https://github.com/user-attachments/assets/cdf670f0-2c05-44cd-92d4-d2ae22b99aec" />

## Command	Description
docker run	Creates and starts a container from an image.
-d	Runs the container in detached mode (background).
-p 9099:80	Maps port 9099 on our local machine to port 80 inside the container.
devescop-pipeline	The Docker image name.
v1	The image version tag.
The long string returned by Docker is the unique container ID.
How Port Mapping Works
Verify the Container
Check that the container is running:
docker ps


Then open the application in your browser:
 ## Building the CI/CD Pipeline with GitHub Actions
Now that we've successfully containerized and tested the application locally, it's time to automate the process using GitHub Actions.

Whenever a developer opens a pull request or pushes a commit to the repository, the pipeline will automatically trigger. We'll break the pipeline into multiple jobs, sometimes referred to as stages.
- Unit Testing: Verify that the individual components of the application work as expected.
- Static Code Analysis: Identify coding issues, unused variables, unused functions, and potential security issues. Additional tools can detect unused dependencies.
- Docker Build: If the previous checks pass, build the Docker image.
- Container Security Scan: Use Trivy to scan the Docker image for known vulnerabilities.
- Push Image: If the image passes our security requirements, push it to GitHub Container Registry (GHCR).
The idea is to fail early. If unit tests, code quality checks, or security scans fail our quality gates, the pipeline should stop rather than publish a potentially vulnerable image.

For security, we'll run validation on pull requests but restrict publishing images to trusted pushes to the main branch.
Updating the Kubernetes Manifest (CI)
Once the Docker image has been built, scanned, and pushed to GitHub Container Registry (GHCR), we'll use a shell script to update the image tag in our Kubernetes deployment manifest.

The updated manifest is then committed and pushed back to the GitHub repository. We'll use a unique image tag, such as the Git commit SHA, to keep track of application versions and make rollbacks easier.

This completes the Continuous Integration (CI) portion of our pipeline.
Continuous Delivery with Argo CD (GitOps)
For the CD portion, we'll use Argo CD.
<img width="805" height="509" alt="image" src="https://github.com/user-attachments/assets/c50cd5a0-63e4-4574-89c5-82666221a26d" />
<img width="746" height="326" alt="image" src="https://github.com/user-attachments/assets/5638ad14-3e62-4235-ba77-980ae4dfe02e" />


Argo CD continuously monitors our GitHub repository and compares the desired state defined in Git with the actual state of our Kubernetes cluster.

Whenever the image tag is updated in the Kubernetes manifest, Argo CD detects the change and, with automated sync enabled, deploys the new version of the application to the Kubernetes cluster.

The benefit of this GitOps approach is that Git becomes our single source of truth. Every deployment is version-controlled, traceable, and auditable, and we can roll back by reverting changes in Git.

Another advantage is that our CI pipeline doesn't need direct access to the Kubernetes cluster. Argo CD handles the deployment, creating a separation between CI and CD.

<img width="819" height="859" alt="image" src="https://github.com/user-attachments/assets/fc8970c3-b3e0-477c-95ec-9af8a15cc1a1" />

<img width="822" height="797" alt="image" src="https://github.com/user-attachments/assets/85afd175-717a-4c8e-b276-456a7d78786a" />

<img width="837" height="401" alt="image" src="https://github.com/user-attachments/assets/c2c5898a-de7b-48d2-b7be-7902888f5e9b" />


