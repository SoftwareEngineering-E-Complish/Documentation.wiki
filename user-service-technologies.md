The User Service employs a variety of modern technologies to manage user data securely and efficiently. Each technology is chosen for its specific features that enhance the functionality and security of user operations on our real estate platform:

### Spring Boot
- Serves as the primary framework for building the User Service. Spring Boot simplifies the development of production-ready web applications and services with its convention-over-configuration approach, embedded server options, and extensive set of features that support everything from security to data management.
- Get started with Spring Boot [here](https://spring.io/projects/spring-boot).

### AWS Cognito
- Provides user authentication and user management functionalities. AWS Cognito is integrated to handle sign-ups, sign-ins, and to securely manage user sessions and tokens, which is crucial for maintaining security and compliance standards.
- Learn more about AWS Cognito [here](https://aws.amazon.com/cognito/).

### Java
- The core programming language used to develop the service. Java offers robustness, security, and portability, which are essential for developing reliable and secure backend services.
- Explore Java documentation [here](https://docs.oracle.com/en/java/).

### Maven
- Used as the build automation tool. Maven simplifies the build process like dependency management and project compilation. It integrates seamlessly with Spring Boot to manage project dependencies and packaging.
- [Dive into Maven here](https://maven.apache.org/).

### Spring Security
- Enhances security features within the application, providing robust authentication and authorization capabilities. It is configured to work seamlessly with AWS Cognito to secure RESTful endpoints and protect user data.
- Get started with Spring Security  [here](https://spring.io/projects/spring-security).

### SpringDoc OpenAPI
- Facilitates API documentation and UI generation. This tool automatically generates and serves dynamic API documentation in a UI format, making it easier for developers to understand and interact with the User Service's endpoints.
- Learn more about SpringDoc OpenAPI  [here](https://springdoc.org/).

### PostgreSQL
- Used as the primary database to store user-related data that does not fit within AWS Cognito's scope, such as application-specific user preferences or settings.
- Explore PostgreSQL  [here](https://www.postgresql.org/).

Each of these technologies plays a pivotal role in ensuring that the User Service operates efficiently and securely, managing user interactions on our platform effectively.
