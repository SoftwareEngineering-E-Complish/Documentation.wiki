# Testing
Our testing strategy was that we implemented unit tests for each service component. These tests focused on testing the individual components to ensure that the services work as intended. In a further step, we created an integration test to test if the service communicates properly with the others.


# Workflow
Our workflow is structured in the following way: In the first step, we analyze the code with SonarCloud. We use SonarCloud to increase the code quality and find security issues, by fixing code smells, security hotspots and bugs found by SonarCloud we improved the code quality and fixed some bugs. Then we run the unit tests of the services and then the integration tests. If we were to run it in production, we would afterward add a deployment step in case all previous steps succeed, which is not implemented yet.