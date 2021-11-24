# Contents
This a set of demo apps, all of which are aimed at for deployment to Azure and Docker containers. These are designed for demos and hands on lab exercises, to be used with Azure and DevOps CI & CD scenarios, where you need "something" to deploy and push through the pipeline.  

The apps are all small, simple standalone web applications but they are designed for ease of deployment, showcasing use of cloud native deployment scenarios and running as containers, rather than complete examples of a fully functioning architecture. 

Example deployment scenarios
- Run locally 
- Run as Docker container
- Run in Kubernetes & AKS
- Run in Azure App Service
- Run in Azure Web App for Containers 
- Run in Azure Container Instance & Container Apps

### List Of Apps
- [Node.js Express](#node.js-demo-app)
- [Vue.js & Go](#vuejs--go-demo-app)
- [.NET](#net-demo-app)
- [Python Flask](#python-flask-demo-app)
- [Java Spring Boot](#java-springboot-demo-app)

---

# Node.js Demo App
## https://github.com/benc-uk/nodejs-demoapp 

This is a simple Node.js web app using the Express framework and EJS templates. It has been designed with cloud demos & containers in mind, to demonstrate capabilities such as auto scaling in Azure, Application Insights monitoring and use of Azure AD for authentication

The app has five basic pages accessed from the top navigation menu, three of which are only lit up when certain configuration variables are set (see 'Optional Features' below):
 - **INFO** - Will show some system & runtime information, and will also display if the app is running from within a Docker container and Kubernetes.  
 - **TOOLS** - Some tools useful in demos, such a forcing CPU load (for autoscale demos), and error pages for use with App Insights
 - **WEATHER** - Gets the location of the client page (with HTML5 Geolocation). The resulting location is used to fetch a weather forecast from the [Dark Sky](http://darksky.net) weather API
 - **TODO** - This is a small todo/task-list app which uses MongoDB as a database.
 - **LOGIN** - When configured with details of an app registered in Azure AD  (id and secret) user login button will be enabled.

![](https://user-images.githubusercontent.com/14982936/55620043-dfe96480-5791-11e9-9746-3b42a3a41e5f.png)

---

# Vue.js & Go Demo App - https://github.com/benc-uk/vuego-demoapp  

This is a simple web application with a Go server/backend and a Vue.js SPA (Single Page Application) frontend.

The Frontend is a SPA written in Vue.js 3. It uses Bootstrap 5 and Font Awesome. In addition Gauge.js is used for the dials in the monitoring view
The Go component is a Go HTTP server based on the std http package and using gopsutils for monitoring metrics, and Gorilla Mux for routing
Features:

* System status / information view
* Geolocated weather info (from OpenWeather API)
* Realtime monitoring and metric view
* Support for user authentication with Azure AD and MSAL
* Prometheus metrics
* API for generating CPU load, and allocating memory

![](https://user-images.githubusercontent.com/14982936/142773576-8f5abb5f-880a-408d-9a2b-ea3d2792378a.png)

---

# .NET Demo App

This is a simple .NET web app using the new minimal hosting model, and Razor pages. It was created from the 'dotnet new webapp' template and modified adding custom APIs, Bootstrap v5, Microsoft Identity and other packages/features.

The app has several basic pages accessed from the top navigation menu, some of which are only lit up when certain configuration variables are set (see 'Optional Features' below):

- **'Info'** - Will show system & runtime information, and will also display if the app is running from within a Docker container and Kubernetes.  
- **'Tools'** - Some tools useful in demos, such a forcing CPU load (for autoscale demos), and error/exception pages for use with App Insights or other monitoring tool.
- **'Monitoring'** - Displays realtime CPU load and memory working set charts, fetched from an REST API (/api/monitoringdata) and displayed using chart.js
- **'Weather'** - (Optional) Gets the location of the client page (with HTML5 Geolocation). The resulting location is used to fetch a weather forecast from the OpenWeather API
- **'User Account'** - (Optional) When configured with Azure AD (application client id and secret) user login button will be enabled, and an user-account details page enabled, which calls the Microsoft Graph API

![](https://user-images.githubusercontent.com/14982936/71717448-0bc47400-2e10-11ea-8bf0-5115d4c8c4a4.png)
### Project: https://github.com/benc-uk/dotnet-demoapp  
### Docker: `docker run --rm -p 5000:5000 ghcr.io/benc-uk/dotnet-demoapp:latest`
### CI/CD: https://github.com/benc-uk/dotnet-demoapp/actions

---

# Python Flask Demo App

This is a simple Python Flask web application designed for demos, to be used with Azure and DevOps scenarios. The app provides system information and a realtime monitoring screen with dials showing CPU, memory, IO and process information.

The app can be run directly via Python or as a container (Dockerfile provided).
Python 3.6+ is required and has been tested on Windows and Linux (Ubuntu 18.04)

Features added on top of the standard template:
- The *'About'* page displays some system basic information (OS, platform, CPUs, IP address etc) and should detect if the app is running as a container or not. 
- The *'Stress'* page will generate CPU load, useful for testing/demoing autoscaling.
- The *'DepCall'* page will let you make a server side HTTP call, useful to demonstrate dependency calls in Application Insights
- The App Insights SDK has been included, so if configured with an instrumentation key, monitoring data can be gathered and sent to Application Insights

![](https://user-images.githubusercontent.com/14982936/30533171-db17fccc-9c4f-11e7-8862-eb8c148fedea.png)
### Project https://github.com/benc-uk/python-demoapp  
### Docker: `docker run --rm -p 5000:5000 ghcr.io/benc-uk/python-demoapp:latest`
### CI/CD: https://github.com/benc-uk/python-demoapp/actions

---

# Java SpringBoot Demo App

This is a simple Java web app built using Spring Boot and OpenJDK 11.

It has been designed with cloud demos & containers in mind, to demonstrate capabilities such as microservice deployment, auto scaling in Azure and Application Insights monitoring

Features:
- The *'Info'* page displays some system basic information (OS, platform, CPUs, IP address etc) and should detect if the app is running as a container or not. 
 - The *'Tools'* page is useful in demos, and has options such a forcing CPU load (for autoscale demos), and error pages for use with App Insights
 - The *'mBeans'* page is a basic Java mBeans explorer, letting you inspect mBeans registered with the JVM and the properties they are exposing
- Azure AD integration for user auth and sign-in 

![](https://user-images.githubusercontent.com/14982936/71443390-87cd0680-2702-11ea-857c-63d34a6e1306.png)
### Project https://github.com/benc-uk/java-demoapp  
### Docker: `docker run --rm -p 8080:8080 ghcr.io/benc-uk/java-demoapp:latest`
### CI/CD: https://github.com/benc-uk/java-demoapp/actions