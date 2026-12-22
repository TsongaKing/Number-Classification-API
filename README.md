# Number Classification API 🔢

[![Java Version](https://img.shields.io/badge/Java-17%2B-blue)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.2-brightgreen)](https://spring.io/projects/spring-boot)
[![Azure](https://img.shields.io/badge/Deployment-Azure%20App%20Service%20%28paused%29-lightgrey)](https://azure.microsoft.com/en-us/products/app-service/web)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A REST API that analyzes numbers and returns mathematical properties (prime, perfect, Armstrong, even/odd) with fun facts from [NumbersAPI](http://numbersapi.com/). Built to deploy to **Azure App Service (Web App)** through a GitHub Actions pipeline. The Azure deployment is paused for now, so there is no live instance: run it locally with the steps in [Getting Started](#getting-started-).


---

## Table of Contents 📑
- [Features](#features-)
- [Tech Stack](#tech-stack-)
- [API Documentation](#api-documentation-)
- [Getting Started](#getting-started-)
- [Azure Deployment](#azure-deployment-)
- [Testing Examples](#testing-examples-)
- [Contributing](#contributing-)

---

## Features ✨
- 🧮 **Number Classification**: Checks if a number is prime, perfect, Armstrong, even/odd.
- 🔍 **Digit Sum Calculation**: Computes the sum of a number's digits.
- 🎉 **Fun Facts**: Fetches interesting math facts from NumbersAPI.
- 🛡️ **Error Handling**: Returns structured JSON errors for invalid inputs.
- 🌍 **CORS Support**: Pre-configured for cross-origin requests.

---

## Tech Stack 🛠️
- **Backend**: Java 17, Spring Boot 3.2.2
- **Cloud Deployment**: Azure App Service (Web App), deployed by GitHub Actions (paused for now)
- **Dependency Management**: Maven
- **HTTP Client**: RestTemplate
- **Testing**: JUnit 5, Mockito

---

## API Documentation 📚

### Endpoint
```http
GET /api/classify-number?number={number}
```

### Parameters
| Name     | Type   | Required | Example  |
|----------|--------|----------|----------|
| `number` | String | Yes      | `371`    |

### Responses

**200 OK**  
```json
{
    "number": 371,
    "is_prime": false,
    "is_perfect": false,
    "properties": ["armstrong", "odd"],
    "digit_sum": 11,
    "fun_fact": "371 is an Armstrong number because 3^3 + 7^3 + 1^3 = 371"
}
```

**400 Bad Request**  
```json
{
    "number": "alphabet",
    "error": true
}
```

---

## Getting Started 🚀

### Prerequisites
- Java 17+
- Maven 3.9+
- [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
- Azure Subscription ([Free Trial](https://azure.microsoft.com/en-us/free/))

### Local Setup
1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/number-classification-api.git
   cd number-classification-api
   ```
2. Build and run:
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```
3. Test locally:
   ```bash
   curl "http://localhost:8080/api/classify-number?number=371"
   ```

---

## Azure Deployment ☁️

The app deploys to an **Azure App Service Web App** (`NumberClassificationAPI`) through the GitHub Actions workflow in [`.github/workflows/master_numberclassificationapi.yml`](.github/workflows/master_numberclassificationapi.yml).

> **Status:** the Azure deployment is paused for now, so there is no live instance. To try the API, run it locally with the steps in [Getting Started](#getting-started-).

### How the pipeline works
1. **Trigger**: a manual run from the Actions tab (**Run workflow**). Automatic deploys on every push to `master` are paused for now; see the comment at the top of the workflow file to turn them back on.
2. **Build job** (Windows runner): sets up Java 17 (Microsoft build), runs `mvn clean install`, and uploads the built JAR as an artifact.
3. **Deploy job**: downloads the JAR, signs in to Azure with OpenID Connect (the workflow requests a short-lived token, so no Azure password or publish profile is stored in the repo), then deploys the JAR to the Web App's Production slot with `azure/webapps-deploy`.

### Secrets the workflow needs
The Azure sign-in uses three repository secrets, created when the Web App's deployment was connected to GitHub: the client ID, tenant ID and subscription ID of the Azure identity that is allowed to deploy.

### Deploying your own copy
1. Create a Java 17 Web App in Azure App Service.
2. In the Web App's **Deployment Center**, connect your GitHub fork. Azure generates the workflow and the three secrets.
3. Start the workflow from the Actions tab and watch the run.

---

## Testing Examples 🧪

### Valid Requests
```bash
# Armstrong + Odd
curl "http://localhost:8080/api/classify-number?number=371"

# Perfect + Even
curl "http://localhost:8080/api/classify-number?number=28"

# Prime
curl "http://localhost:8080/api/classify-number?number=7"
```

### Invalid Requests
```bash
curl "http://localhost:8080/api/classify-number?number=3.14"
curl "http://localhost:8080/api/classify-number?number=abc"
```

---

## Contributing 🤝
1. Fork the repository.
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```
3. Commit changes:
   ```bash
   git commit -m "Add your feature"
   ```
4. Push to branch:
   ```bash
   git push origin feature/your-feature
   ```
5. Open a Pull Request.

---

## License 📄
Distributed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Happy number crunching on Azure!** 🚀  
