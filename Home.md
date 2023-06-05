# Introducing UI for Spring Actuator Loggers

We're excited to introduce a new open-source project: [UI for Spring Actuator Loggers](https://github.com/eydunn/ui-for-spring-actuator-loggers/). This project provides a user interface for the Spring Actuator loggers endpoint, making it easier than ever to manage your application's logging levels.

## What is UI for Spring Actuator Loggers?

UI for Spring Actuator Loggers is a React application that interacts with the loggers endpoint of a Spring Boot application's Actuator. It fetches the current logging levels and allows you to change them directly from the UI.

The UI displays a dropdown for each logger in your application. You can select a new logging level from the dropdown, and the UI will send a POST request to the loggers endpoint to update the level. The UI also displays the effective logging level for each logger.

One of the key benefits of this tool is that it allows you to change log levels in a single pod of multiple replicas without the need to take a service down or change environment variables. This makes it a quick and efficient option for managing your application's logging levels.

## Getting Started

To use UI for Spring Actuator Loggers, you'll need to configure CORS settings for your Spring Boot application's loggers endpoint. Here's an example of how to do this in your application.properties file:

```
management.endpoints.web.cors.allowed-origins=*
management.endpoints.web.cors.allowed-methods=OPTIONS, GET, POST
management.endpoints.web.cors.allowed-headers=*
```

Once you've configured CORS, you can run the UI locally using npm:

```
npm start
```

This will start the UI in development mode. Open http://localhost:3000/ to view it in your browser.

## Deploying the UI

UI for Spring Actuator Loggers can be deployed to any static file server. The project includes instructions for deploying to GitHub Pages, making it easy to share your UI with others.

## Contributing

We welcome contributions to UI for Spring Actuator Loggers! Whether you're fixing bugs, improving the UI, or adding new features, your contributions are appreciated. Check out the project on [GitHub](https://github.com/eydunn/ui-for-spring-actuator-loggers/) to get started.

