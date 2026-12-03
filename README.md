# Microservices Integration Demo

This project demonstrates the integration of microservices using Node.js, along with testing endpoints using SOAPUI and automating the CI/CD process with GitHub Actions.

## Overview

The microservices architecture consists of two services:
- **Service A**: Handles specific business logic and exposes certain endpoints.
- **Service B**: Interacts with Service A and provides additional functionality.

This project includes the necessary setup for both services, integration testing with SOAPUI, and a CI/CD pipeline using GitHub Actions.

## Project Structure

```
microservices-integration-demo
├── src
│   ├── service-a
│   │   ├── app.js
│   │   └── routes.js
│   ├── service-b
│   │   ├── app.js
│   │   └── routes.js
│   └── tests
│       └── soapui-project.xml
├── .github
│   └── workflows
│       └── ci.yml
├── package.json
├── README.md
└── docs
    ├── architecture.md
    ├── soapui-integration.md
    └── github-actions.md
```

## Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone https://github.com/mercadoalex/microservices-integration-demo.git
   cd microservices-integration-demo
   ```

2. **Install Dependencies**
   Ensure you have Node.js installed. Then run, from the repository root:
   ```bash
   npm install
   ```

3. **Run the Services**
   Open two terminal windows and run the following commands:
   - For Service A:
     ```bash
     node src/service-a/app.js
     ```
   - For Service B:
     ```bash
     node src/service-b/app.js
     ```

4. **Run SOAPUI Tests**
   Open SOAPUI and import the `src/tests/soapui-project.xml` file to run the integration tests.

## Configuration

Each service reads one environment variable:

| Variable | Used by | Default | Description |
| --- | --- | --- | --- |
| `PORT` | Service A | `3000` | Port Service A listens on |
| `PORT` | Service B | `3001` | Port Service B listens on |

Both services read the same `PORT` variable, so set it per command rather than exporting it in your shell. If it is exported once, both services try to use the same port and the second one fails to start:

```bash
PORT=4000 node src/service-a/app.js
PORT=4001 node src/service-b/app.js
```

The SOAPUI project (`src/tests/soapui-project.xml`) uses the default ports. If you change them, update the URLs in that file as well.

## Usage Examples

| Service | Method | URL | Response |
| --- | --- | --- | --- |
| Service A | `GET` | `http://localhost:3000/api/service-a/endpoint1` | JSON message |
| Service A | `POST` | `http://localhost:3000/api/service-a/endpoint2` | Echoes the JSON body back |
| Service B | `GET` | `http://localhost:3001/service-b/endpoint` | Plain text greeting |

## Verifying the Services

Once both services are started, check them with `curl`:

```bash
curl http://localhost:3000/api/service-a/endpoint1
# {"message":"Response from Service A - Endpoint 1"}

curl -X POST -H "Content-Type: application/json" -d '{"sample":"data"}' \
  http://localhost:3000/api/service-a/endpoint2
# {"message":"Data received in Service A - Endpoint 2","data":{"sample":"data"}}

curl http://localhost:3001/service-b/endpoint
# Hello from Service B!
```

Each service also prints a line when it starts, for example `Service A is running on http://localhost:3000` and `Service B is running on port 3001`.

## Troubleshooting

- **`Error: listen EADDRINUSE: address already in use :::3000`** (or `:::3001`): another process is already using that port, often an earlier copy of the service that is still running. Stop it, or start the service on a free port with `PORT=<port>`. To see what holds the port, run `lsof -i :3000` (macOS/Linux) or `netstat -ano | findstr :3000` (Windows).
- **`Error: Cannot find module 'express'`**: the dependencies are not installed. Run `npm install` in the repository root (where `package.json` is), then start the service again.
- **`Cannot GET /...` (HTTP 404)**: the URL does not match a route. The services have no root or `/health` route; use the paths listed under [Usage Examples](#usage-examples). Note that Service B's routes are under `/service-b`, not `/api/service-b`.
- **`curl: (7) Failed to connect`** / connection refused: the service is not running or is on a different port. Check the terminal where you started it for the startup message or an error.
- **SOAPUI tests fail to connect**: make sure both services are running on the default ports `3000` and `3001`, or update the URLs in `src/tests/soapui-project.xml`.

## Documentation

- [Architecture](docs/architecture.md): Detailed architecture of the microservices.
- [SOAPUI Integration](docs/soapui-integration.md): Instructions on how to set up and run SOAPUI tests.
- [GitHub Actions](docs/github-actions.md): Overview of the CI/CD setup using GitHub Actions.

## Contributing

Feel free to fork the repository and submit pull requests for any improvements or features you would like to add.