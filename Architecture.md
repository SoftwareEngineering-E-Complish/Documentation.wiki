## Services overview

This project is structured around five core services and two additional components, each catering to specific functionalities within the ecosystem. The diagram below provides an overview of these components, the frameworks that were used to implement them and their interactions, illustrating the comprehensive architecture of the project.

![Unbenanntes Diagramm-3 drawio](https://github.com/SoftwareEngineering-E-Complish/Documentation/assets/85879403/243b111a-7c52-401b-8151-9b80c040549b)

## Services description

In the following, the services are described briefly. Please follow the links to learn more about each individual service. The five core services are: 

1. **[[LLM Service]] :** A FastAPI-based service leveraging OpenAI's Language Model (LLM) to generate JSON data according to requirements defined in an OpenAPI schema. This service is pivotal for realizing the feature of querying real estate properties using natural language, which is one of the core features of our application.

2. **[[Inventory Service]] :** This backend service is responsible for persisting real estate listings. It acts as a central repository that stores and manages property details, ensuring data consistency and availability across the system.

3. **[[Service Manager]] :** Serving as the communication hub, this component orchestrates interactions between the various services (see diagram above). It ensures that data flows seamlessly across the system, facilitating efficient operations and maintenance of service integrity.

4. **[[User Service]] :** This service is dedicated to user management and interfaces directly with the user database. It supports essential functionalities such as user authentication, account management, and retrieval of user-specific details.

5. **[[Frontend Service]] :** The visual interface of the project, providing a user-friendly experience that allows interaction with the system’s features. It integrates closely with the backend services to display data and respond to user inputs effectively.

Additionally, the project includes:

6. **[[Property Images Service]]**: Microservice designed for handling image hosting on S3. This service manages the storage, retrieval, and maintenance of property images, enhancing the real estate listings with visual data.

7. **PosGis Database**: Extension for the PostgreSQL relational database system, designed to manage geospatial data efficiently. It enhances PostgreSQL with support for geographic objects, allowing it to perform location queries, store maps, and handle spatial data types through SQL. It is used for supporting the persistence of data and for handling the maps feature effectively.

