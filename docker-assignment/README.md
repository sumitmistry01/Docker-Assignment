DevOps Docker Assignment1. Five DevOps ConceptsContainerization (Docker): This is the practice of packaging code and its dependencies (like libraries and settings) into a single "container." Unlike Virtual Machines, containers share the host OS kernel, making them lightweight and fast. This ensures the application works the same on a developer's laptop as it does on a production server.CI/CD (Continuous Integration/Continuous Deployment): A method to frequently deliver apps to customers by introducing automation into the stages of app development. CI is about merging code changes back to a shared branch frequently (automated testing), and CD is about automatically releasing those changes to the repository or production.Infrastructure as Code (IaC): Managing and provisioning computer data centers through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools. For example, using a Dockerfile to define an environment is a basic form of this.Version Control (Git): A system that records changes to a file or set of files over time so that you can recall specific versions later. It allows multiple developers to work on the same project simultaneously without overwriting each other's work.Microservices: An architectural style that structures an application as a collection of services that are highly maintainable and testable, loosely coupled, independently deployable, and organized around business capabilities.2. Execution Report & CommandsTo complete this assignment, I performed the following steps in my Ubuntu environment.A. Docker OperationsFirst, I created the Dockerfile and built the image:# Build the docker image from the current directory
docker build -t my-linux-ops .

# Run the container in interactive mode to test Linux commands
docker run -it my-linux-ops
B. Git & GitHub OperationsAfter creating the files, I pushed the code to my GitHub repository:# Initialize a new git repository
git init

# Add the files to the staging area
git add Dockerfile README.md

# Commit the changes
git commit -m "Initial commit for DevOps assignment"

# Rename branch to main (standard practice)
git branch -M main

# Add the remote repository URL (Replace URL with actual repo)
git remote add origin [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)

# Push the code to GitHub
git push -u origin main
3. Learning OutcomesHow this helps learn DevOps, Linux, Git, and Docker:Docker: By writing the Dockerfile, I learned how to automate the setup of an operating system. I learned how RUN commands execute installation scripts and how CMD sets the default behavior. It showed me how to create isolated environments.Linux: Inside the Docker container (and while setting it up), I used package managers like apt-get and file manipulation commands. This reinforced my understanding of the Linux file system and package management.Git: I learned the workflow of init, add, commit, and push. This taught me how to save the history of my configuration files and share them safely on the cloud.DevOps Mindset: The entire process combined infrastructure (the Dockerfile) with version control (Git), which is the foundational workflow of any DevOps engineer.
