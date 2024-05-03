## Service Manager Overview

The Service Manager is a sophisticated routing tool built with Python and FastAPI, designed to manage and route requests in a distributed web service architecture.

### Functionality

1. **Request Routing**: It acts as an intermediary that accepts requests from the frontend and directs them to the appropriate backend services based on the request path and method. For example, it routes inventory queries, user management tasks, and image service requests to their respective services.

2. **Service Integration**: Integrates multiple services like inventory, user management, and image services. Each service is accessible through specific endpoints, managed and routed by the Service Manager.

3. **Authorization and Security**: Implements security by distinguishing between routes that require user authentication and those that do not. Authenticated routes use a token verification process to ensure that only valid requests are processed.

4. **Error Handling**: Enhances robustness by managing errors and exceptions, providing meaningful error responses to the frontend.

5. **Dynamic Data Handling**: Supports dynamic request handling, including GET, POST, PUT, and DELETE operations, adapting to various data types and operations like form data processing and JSON.

6. **Geolocation Integration**: Features integration with a geolocation API to enrich property data with latitude and longitude based on address information.

### Technical Stack

Visit the [Service Manager Technologies](Service-Manager-Technologies) for more details about technologies used.
