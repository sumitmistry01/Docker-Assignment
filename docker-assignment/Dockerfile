# Use the official Ubuntu base image
FROM ubuntu:latest

# Add metadata to the image
LABEL maintainer="student@example.com"
LABEL description="A basic Linux environment for DevOps assignment"

# update the package list to ensure we get the latest versions
# and install basic Linux tools (curl, vim, git, ping, etc.)
# -y flag automatically answers "yes" to prompts
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    git \
    iputils-ping \
    net-tools \
    htop \
    tree \
    && rm -rf /var/lib/apt/lists/*

# Set the working directory inside the container
WORKDIR /usr/src/app

# Default command to run when the container starts
# /bin/bash allows us to enter the interactive terminal
CMD ["/bin/bash"]






