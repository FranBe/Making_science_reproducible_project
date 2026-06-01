FROM python:3.12-slim

WORKDIR /workspace

# Installing UV
RUN curl -LsSf https://astral.sh/uv/install.sh | sh

# Adding UV to PATH
ENV PATH="/root/.local/bin:$PATH"   

# Copying the project files
COPY pyproject.toml uv.lock ./

# Installing dependencies using UV
RUN uv sync --no-dev    

# Copying the rest of the project files
COPY main.py ./

# Command to run the application
CMD ["uv", "run", "main.py"]    
