# Getting Started

## Prerequisites

Ensure you have Python 3 installed.

## Installation

1. Clone the repository:
```bash
git clone https://github.com/swissmarley/openai-suite.git
cd openai-suite
```

2. Install the required packages:
```bash
pip install -r requirements.txt
```

## Configuration
- Create or modify the .env file in the project root:
```makefile
OPENAI_API_KEY=your_openai_api_key_here
FLASK_SECRET_KEY=a_secret_key_for_session_management
```

## Running the Application

- To start the application, run:
```bash
flask run
```

- Open your browser and navigate to `http://127.0.0.1:5000`.

## Docker Setup
- To build and run the application in a Docker container:
```bash
export OPENAI_API_KEY=your_openai_api_key_here
docker run -p 5000:5000 ghcr.io/swissmarley/openai-suite:latest
```

- Pulling the latest image from GHCR.io is the best option for run this app, alternatively you can make a local install:
```bash
export OPENAI_API_KEY=your_openai_api_key_here
docker build -t openai-suite .
docker run -p 5000:5000 openai-suite
```