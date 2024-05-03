### FastAPI

- FastAPI is the core web framework used for building the Service Manager. It provides powerful features for building APIs with Python 3.6+ based on standard Python type hints. The key features of FastAPI utilized in the Service Manager include asynchronous request handling, automatic data model validation, and generation of interactive API documentation using Swagger UI.
- FastAPI's asynchronous capabilities ensure that the Service Manager can handle I/O-bound tasks efficiently, which is crucial for routing requests and handling responses from various services. Its ability to automatically validate incoming data against predefined schemas reduces bugs and development time.
- Dive into the documentation: [FastAPI Documentation](https://fastapi.tiangolo.com/)

### Uvicorn

- Uvicorn is used as the ASGI server for the Service Manager, which is a lightweight, super-fast server for ASGI applications. In the context of Service Manager, Uvicorn is responsible for receiving HTTP requests and serving them to FastAPI for processing.
- The use of Uvicorn contributes to the high performance of the Service Manager by handling concurrent requests in a non-blocking manner. Its compatibility with the ASGI specification allows for greater scalability and the ability to handle large volumes of requests.
- **Documentation**: [Uvicorn Documentation](https://www.uvicorn.org/)

### HTTPX

- HTTPX is employed to make HTTP calls to external services and APIs from within the Service Manager. This is integral to functionalities such as fetching geolocation data, communicating with inventory and user management services, and posting updates or retrieving data.
- HTTPX supports both synchronous and asynchronous network requests. Its async capabilities are particularly beneficial in the Service Manager to maintain non-blocking request flows and improve the throughput of network I/O operations.
- **Documentation**: [HTTPX Documentation](https://www.python-httpx.org/)

### Logging

- The Service Manager uses the Python `logging` library to track and log runtime activities. This aids in debugging by capturing information about the service's operation, such as request handling, errors, and system messages.
- Effective logging provides transparency into the application’s behavior and is critical for diagnosing issues, monitoring application health, and making informed decisions regarding maintenance and scalability.
- **Documentation**: [Logging in Python Documentation](https://docs.python.org/3/library/logging.html)

### Starlette

- FastAPI is built on top of Starlette for the web parts. Thus, Service Manager indirectly utilizes Starlette for low-level HTTP request and response handling, websockets, and background tasks.
- Starlette’s features allow for more control over the request/response lifecycle, which is useful for customizing the routing logic and for tasks that run in the background without blocking incoming HTTP requests.
- **Documentation**: [Starlette Documentation](https://www.starlette.io/)

