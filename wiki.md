# Getting Started

Welcome to the documentation for our real estate platform, where users can explore, list, and express interest in properties. Our platform uniquely integrates a large language model to interpret natural language queries, setting filters automatically to improve user experience.

## Project Overview

Our real estate platform offers a comprehensive suite of features allowing users to:
- Search for houses using filters, sorting options, and view their results in both list and map views.
- Registered users can create their own property listings.
- Users can declare interest in properties and view properties they have declared interest in.
- Property owners can see which users have declared interest in their properties.
- Utilize natural language queries to simplify searching thanks to our LLM service that processes these queries and sets the appropriate filters.

## Prerequisites

Before setting up the project, ensure you have the following installed and set up:

- **Docker**: Needed to containerize and run our services.
- **OpenAI API key**: Required if you intend to use the LLM service in OpenAI mode.
- **AWS CLI**: Necessary for interacting with AWS services if using the real user manager. Ensure the following environment variables are set:
  - `USER_SERVICE_AWS_ACCESS_KEY_ID`
  - `USER_SERVICE_AWS_SECRET_ACCESS_KEY`
  - `USER_SERVICE_AWS_REGION`
- **AWS Cognito**: For user authentication, set up a user pool and configure:
  - `COGNITO_CLIENT_ID`
  - `COGNITO_USER_POOL_ID`
  - `COGNITO_HOSTED_UI_BASE_URL`
- **AWS S3**: For the image service, ensure you have:
  - `IMG_AWS_ACCESS_KEY_ID`
  - `IMG_AWS_SECRET_ACCESS_KEY`

## Installation Instructions

To get the platform up and running, follow these steps based on your operational mode preference:

### Constant Response Mode

1. Navigate to the root directory of the project.
2. Run the following command to start the services:
    ```bash
    docker compose up
    ```
3. Access the application at [http://localhost:8000](http://localhost:8000).

### OpenAI Mode (Requires OpenAI API Key)

1. Navigate to the root directory.
2. Add the `OPENAI_API_KEY` to the `.env` file.
3. Start the services using:
    ```bash
    docker compose -f docker-compose-real-llm.yaml up
    ```
4. Access the application at [http://localhost:8000](http://localhost:8000).

### Constant Response with User Manager

1. Navigate to the root directory.
2. Execute the following command:
    ```bash
    docker compose -f docker-compose-with-user-manager.yaml up
    ```
3. Access the application at [http://localhost:8000](http://localhost:8000).

### All Services in Production Mode

1. Navigate to the root directory.
2. Update the `.env` file with the `OPENAI_API_KEY`.
3. Start all services by running:
    ```bash
    docker compose -f docker-compose-real-llm-with-user-manager.yaml up
    ```
4. Access the application at [http://localhost:8000](http://localhost:8000).

## Running the Project

Follow the installation instructions based on your chosen configuration to start the application. Ensure all prerequisites are met to avoid any disruptions during setup or operation.
