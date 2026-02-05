# AI-Assisted Bug Resolution Time Estimation System

## Overview

This project is developed as part of a Master’s thesis titled:

**“Enhancing Bug Resolution Time Estimation with AI in Spring Boot Microservices”**

The system provides an AI-assisted approach to estimating software bug resolution time by analyzing Jira issues and related metadata. It integrates Spring Boot microservices, Jira Cloud REST APIs, and Large Language Models (LLMs) to generate explainable and consistent effort estimations.

The frontend is implemented using **Angular**, enabling interactive visualization, model configuration, and comparison of AI-based estimations.

---

## Objectives

- Automate bug resolution time estimation using AI
- Integrate real-world Jira issue data via Jira Cloud APIs
- Provide explainable AI outputs with optional markdown reasoning
- Compare multiple AI models and providers
- Measure estimation stability, variance, and response latency
- Support engineering decision-making through visual analytics

---

## System Architecture

The system follows a microservices-based architecture.

### Main Components

- **API Gateway** – Central entry point for all client requests
- **Issue Service** – Fetches and normalizes Jira issue data
- **AI Integration Service** – Communicates with AI providers (LLMs)
- **Estimation Service** – Aggregates results and calculates metrics
- **Project Service** – Manages Jira project metadata
- **User Service** – Authentication and access control
- **Frontend (Angular)** – User interface and visualization layer
- **Database (MySQL)** – Persistent storage
- **Redis** – Session and caching support

---

## Frontend (Angular)

The Angular-based frontend provides:

- Jira issue selection
- AI model selection
- Enable/disable markdown explanations
- Temperature configuration for AI models
- Additional instruction input for AI reasoning
- Visualization of:
  - Estimated resolution time
  - Model comparison
  - Stability and variance
  - Response latency metrics

The frontend communicates with backend services through the API Gateway.

---

## AI Estimation Workflow

1. Jira issue data is retrieved (description, comments, metadata)
2. Context-aware AI prompts are generated
3. Selected AI models process the input
4. Multiple runs are executed for stability analysis
5. Results are aggregated and evaluated using defined metrics

---

## Evaluation Metrics

The system evaluates AI performance using the following metrics:

- Estimated Resolution Time
- Response Time (Latency)
- Estimation Variance
- Response Time Variance
- Stability Index
- Confidence Interval Bounds
- Explainability (Markdown vs Plain Text)

---

## Data Privacy and Ethics

Due to organizational privacy policies, real industrial Jira data could not be directly shared.

To address this:
- Defect descriptions and discussions were manually created based on guidance from an industry project manager
- AI-generated data was used only to simulate realistic scenarios
- No confidential or proprietary data is stored
- The system is designed with strict access control in mind

---

## Technology Stack

### Backend
- Java 21
- Spring Boot
- Spring Cloud (Gateway, Eureka, Feign)
- MySQL
- Redis
- Lombok

### Frontend
- Angular
- Chart.js

### AI Integration
- Gemini API
- DeepSeek API

### Tools
- Maven
- Node.js
- Git
- IntelliJ IDEA
- Visual Studio Code

---

## Running the Project

### Prerequisites
- Java 21+
- Maven
- MySQL
- Node.js
- Jira Cloud API credentials

### Backend
```bash
mvn clean install
mvn spring-boot:run
