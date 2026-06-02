# Use Python 3.12 as the base image
FROM python:3.12-slim

# Set the working directory in the container
WORKDIR /app

# Install system dependencies for data science packages
RUN apt-get update && apt-get install -y \
    build-essential \
    libcurl4-openssl-dev \
    libssl-dev \
    libffi-dev \
    && apt-get clean

# Print the current working directory to verify it's set correctly
RUN echo "$PWD"

# Copy the requirements file into the container
COPY requirements.txt .

# Install Jupyter Lab and common data science packages

RUN pip install --no-cache-dir \
    -r requirements.txt \
    && pip install --upgrade pip

# Expose Jupyter Lab's default port
EXPOSE 8888

# Set the default command to launch Jupyter Lab (only for local development, not recommended for production)
CMD ["jupyter", "lab", "--ip=*", "--port=8888", "--no-browser", "--allow-root", "--NotebookApp.token=''"]

# Optional: you can use this line if you don't want to disable the token authentication (not recommended for production)
#CMD ["jupyter", "lab", "--ip=*", "--port=8888", "--no-browser", "--allow-root"]