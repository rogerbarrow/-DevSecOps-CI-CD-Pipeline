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

