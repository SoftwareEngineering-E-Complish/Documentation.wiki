### Installation
Follow these steps to manually install and run the LLM Service:
#### Install dependencies
```bash
pip install -r requirements.txt
```
#### OpenAI api key 
Set your OpenAI API key as an environment variable to enable interaction with the OpenAI service:
```bash
export OPENAI_API_KEY={your openai key}

```

For testing purposes, you can set the service to return a constant response. This mode bypasses the need for an OpenAI API key:

```bash
export TEST_MODE=constant_response
```
#### Run llm service
Start the service using Uvicorn with the specified log configuration and port:
```bash
uvicorn app.main:app --log-config=log_conf.yaml --port 8888
```


### Intallation with Docker
For ease of deployment, you can also use Docker to build and run the LLM Service.
#### Build image
From the root directory, build your Docker image:

```bash
docker build -t llm_service .
```

#### Run image on port 8888
To run the image with the OpenAI API key:
```bash
docker run -e OPENAI_API_KEY={your OpenAI api key} -p 8888:8888 llm_service
```
To run the image in constant response mode for testing:

```bash
docker run -e TEST_MODE=constant_response -p 8888:8888 llm_service
```