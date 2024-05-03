## Prerequisites

Before setting up the User Service, make sure you have the following requirements ready. You may skip this section if you're running the mocked User Manager.

1. **Environment Variables Setup:**

    Set up the necessary AWS Cognito and environment variables to integrate with AWS services:

    ```bash
    USER_SERVICE_AWS_ACCESS_KEY_ID=***
    USER_SERVICE_AWS_SECRET_ACCESS_KEY=***
    USER_SERVICE_AWS_REGION=***

    COGNITO_CLIENT_ID=***
    COGNITO_USER_POOL_ID=***
    COGNITO_HOSTED_UI_BASE_URL=***
    ```
    

## Local Development

To run the application locally, follow these steps:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/SoftwareEngineering-E-Complish/user_service.git
   cd your-repository
   ```

2. **Build the application:**
    
    ```bash
    mvn clean install
    ```

3. **Run the application:**
    
    ```bash
    mvn spring-boot:run
    ```

    The application will start and be accessible at http://localhost:8080.


## Docker Container

To run the application in a Docker container, you'll need Docker installed on your machine. Follow these steps:

1. **Build the Docker image:**
    
    ```bash
    docker build -t <your-image-name> .
    ```

2. **Run the Docker container:**
    
    ```bash
    # real User Manager (AWS Cognito)
    docker run -e AWS_REGION=$AWS_REGION -e AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY -e CLIENT_ID=$CLIENT_ID -e USER_POOL_ID=$USER_POOL_ID -e HOSTED_UI_BASE_URL=$HOSTED_UI_BASE_URL -p 8080:8080 <your-image-name>
   
    # mocked User Manager
    docker run -p 8080:8080 <your-image-name>
    ```

The application will start within the Docker container and be accessible at http://localhost:8080.


## API Documentation
After successfully setting up the service, explore the API endpoints through the Swagger UI.
You can view detailed endpoint documentation and interact with the API at http://localhost:8005/docs.
