# Cognio — AI-Powered Adaptive Learning Companion

<p align="center">
  <strong>A platform-agnostic AI learning companion designed to make digital learning more accessible, adaptive, and interactive.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-blue?logo=googlechrome" alt="Manifest V3">
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/Machine%20Learning-XGBoost-orange" alt="XGBoost">
  <img src="https://img.shields.io/badge/AI-Ollama-black?logo=ollama" alt="Ollama">
</p>

---

## 1. Overview

**Cognio** is an AI-powered adaptive learning companion developed as a Chrome Extension using the Manifest V3 architecture.

It aims to improve the digital learning experience by combining behavioral analysis, cognitive strain detection, visual question solving, quiz generation, and personalized explanations in a single browser-based interface.

Traditional digital learning platforms generally present the same content in the same format regardless of a learner's engagement, pace, or difficulty in understanding a topic. Cognio explores a more adaptive approach by observing learning interaction patterns and providing assistance when required.

Rather than functioning as just another AI chatbot, Cognio combines:

- Behavioral learning signal collection.
- Machine learning-based cognitive strain prediction.
- User-approved adaptive explanations.
- AI-powered visual question solving.
- Automatic quiz generation.
- Context-aware follow-up assistance.

Cognio is designed to work across educational websites without requiring a separate learning application for each platform.

### Project Links

- **GitHub Repository:** https://github.com/Jigyasa-d/cognio
- **Developer:** Jigyasa Diwakar
- **Project Type:** AI/ML + Browser Extension
- **Extension Architecture:** Chrome Manifest V3
- **Current Deployment:** Local development and demonstration setup

---

## 2. Problem Statement

Online learning platforms provide access to a large amount of educational content, but they do not always account for individual differences in learning behavior.

Learners may experience:

- Difficulty understanding complex explanations.
- Cognitive overload while processing large amounts of information.
- Repeated unsuccessful attempts at solving questions.
- Difficulty identifying when they need additional support.
- Limited personalization in conventional learning interfaces.
- Fragmented tools for solving questions, practicing concepts, and receiving explanations.

Most learning tools operate independently. A learner may need one application for question solving, another for quizzes, and another for explanations.

**Cognio addresses this gap by bringing multiple learning-support capabilities into one browser-based companion.**

It aims to identify potential learning difficulties through interaction patterns and make relevant assistance available without automatically interrupting the learner.

---

## 3. Project Objectives

The primary objectives of Cognio are:

1. **Adaptive Learning:** Explore personalized learning assistance based on observed behavioral indicators.
2. **Cognitive Strain Detection:** Use machine learning to identify interaction patterns associated with potential learning difficulty.
3. **User-Controlled Assistance:** Allow learners to approve adaptive explanations instead of automatically changing the learning experience.
4. **Visual Problem Solving:** Enable learners to submit screenshots or selected webpage regions for AI-assisted question solving.
5. **Interactive Assessment:** Generate quizzes from submitted learning material.
6. **Contextual Assistance:** Provide follow-up conversations related to the current learning task.
7. **Platform Independence:** Make learning assistance accessible through a Chrome extension across supported educational websites.

---

## 4. Key Features

### 4.1 Cognitive Strain Detection

Cognio incorporates a behavioral monitoring and machine learning pipeline to estimate potential cognitive strain during learning sessions.

The extension collects learning interaction signals, processes them into behavioral features, and sends the resulting information to the backend for analysis.

The backend communicates with an XGBoost-based machine learning service to predict the learner's strain category.

The system uses the prediction to determine whether additional learning assistance may be useful.

**Workflow:**

1. The learner interacts with educational content.
2. The extension observes relevant interaction signals.
3. Behavioral information is transformed into model input features.
4. The extension sends the features to the FastAPI backend.
5. FastAPI forwards the prediction request to the ML service.
6. The XGBoost model predicts a cognitive strain category.
7. The result is returned to the extension.
8. When assistance is appropriate, Cognio can present an intervention prompt.

The system is designed to support user-controlled assistance rather than automatically modifying the learner's content.

**Important:** Cognitive strain predictions are experimental estimates based on interaction patterns. They are not medical or psychological diagnoses.

### 4.2 Behavioral Learning Signal Collection

Cognio observes interaction patterns that can provide information about how a learner is engaging with a webpage.

The learning script is responsible for collecting and processing relevant browser interaction signals.

Examples of monitored interaction categories include:

- Scrolling activity.
- Page focus and loss of focus.
- Interaction and engagement patterns.
- Question-solving attempts and related learning events.
- Time-related behavioral indicators.

These signals are processed into structured features before being submitted to the backend.

The collected signals are intended to support learning assistance, not to establish a definitive assessment of a person's cognitive state.

### 4.3 Adaptive Explanations

Cognio provides AI-assisted explanations designed to make difficult learning material easier to understand.

When a learner needs additional assistance, the system can use contextual information and behavioral summaries to generate an alternative explanation.

The adaptation workflow is:

1. Behavioral analysis identifies a potential need for assistance.
2. Cognio presents an intervention or makes manual adaptation available.
3. The learner reviews and approves the adaptation.
4. The extension sends the adaptation request to FastAPI.
5. The backend processes the request using the configured language model.
6. The generated explanation is returned to the extension.
7. The learner can review the alternative explanation.

The implementation uses Ollama-hosted language models for local inference in the current setup, with external AI integration also configured for selected adaptation functionality.

**A key design principle is learner control:** the system should not automatically replace educational content without the learner's approval.

### 4.4 Visual Question Solver

The Visual Solver allows learners to submit questions directly from educational webpages.

Instead of manually copying and pasting a question into an external AI tool, learners can use Cognio's browser interface.

Supported input workflows include:

- Screenshot capture of the visible webpage.
- Selected-region capture.
- Image upload.
- Additional webpage text for question context.

**Processing workflow:**

1. The learner captures a question or uploads an image.
2. The Chrome extension processes the image.
3. The image and optional question context are sent to the backend.
4. FastAPI forwards the request to the visual-solving service.
5. The configured vision-language model processes the question.
6. The response is returned to the extension.
7. Cognio displays the generated solution.

The current local setup uses **Qwen2.5-VL:3B through Ollama** for visual question-solving functionality.

This allows the system to process visual question content rather than relying exclusively on manually extracted text.

### 4.5 AI-Powered Quiz Generation

Cognio includes a quiz-generation feature that helps learners practice concepts from submitted learning material.

The learner can provide relevant content or a captured question context, and the backend generates quiz material using the configured AI workflow.

The quiz-generation pipeline:

1. The learner opens the Quiz tab.
2. Relevant content or input is submitted.
3. The extension sends the request to the backend.
4. The quiz-generation service processes the content.
5. Generated questions are returned to the extension.
6. The learner can use the generated quiz for practice.

This feature complements visual problem solving by supporting active recall and self-assessment.

### 4.6 Follow-Up Learning Chatbot

Cognio provides a contextual chatbot to support additional questions after an explanation or problem-solving interaction.

Instead of requiring the learner to start a completely separate conversation, the chatbot can use the available learning context to support follow-up assistance.

Use cases include:

- Asking for clarification about a generated solution.
- Requesting a simpler explanation.
- Understanding an individual problem-solving step.
- Asking related conceptual questions.
- Exploring alternative approaches to a question.

The extension communicates with the backend through the learning chat API.

---

## 5. System Architecture

Cognio follows a modular architecture that separates browser-side interaction, backend processing, machine learning inference, and AI-powered generation.

### High-Level Architecture

```mermaid
flowchart TD
    A["Educational Websites"] --> B["Cognio Chrome Extension"]
    B --> C["Behavioral Signal Collection"]
    B --> D["Visual Solver"]
    B --> E["Quiz Generation"]
    C --> F["FastAPI Backend"]
    D --> F
    E --> F
    F --> G["XGBoost ML Service"]
    F --> H["Ollama / Vision-Language Model"]
    F --> I["External AI Integration"]
    G --> J["Strain Prediction"]
    H --> K["AI-Generated Responses"]
    I --> K
    J --> B
    K --> B
    B --> L["Learner-Controlled Assistance"]
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Chrome Extension | Browser interface, webpage interaction, screenshot capture and feature communication |
| `content.js` | Injects the Cognio widget and handles webpage-level interactions |
| `learning.js` | Collects and processes behavioral learning signals |
| `background.js` | Handles extension messages, screenshot capture and backend API requests |
| FastAPI | Provides REST endpoints and coordinates backend services |
| XGBoost | Predicts cognitive strain from structured behavioral features |
| Ollama | Hosts local language and vision-language model inference |
| Qwen2.5-VL:3B | Supports visual question understanding and solving |
| OpenAI API | Supports configured external AI adaptation functionality |
| Docker Compose | Coordinates backend, ML, retraining and frontend services |

---

## 6. Technology Stack

### Frontend and Browser Extension

| Technology | Purpose |
|---|---|
| JavaScript | Extension logic and browser interactions |
| HTML | Extension interface |
| CSS | Widget styling and presentation |
| Chrome Extension Manifest V3 | Extension architecture and lifecycle |
| Chrome Extension APIs | Tab capture, messaging, storage and extension functionality |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| Pydantic | Request validation and data structures |
| Docker | Backend containerization |
| Docker Compose | Multi-service orchestration |

### Machine Learning and AI

| Technology | Purpose |
|---|---|
| XGBoost | Cognitive strain classification |
| Ollama | Local model serving |
| Qwen2.5-VL:3B | Vision-language inference |
| OpenAI API | Configured external AI integration |
| Python ML ecosystem | Feature processing and model execution |

### Infrastructure

| Technology | Purpose |
|---|---|
| Docker Compose | Service management |
| Cloudflare Tunnel | Planned temporary remote access for beta testing |
| Git and GitHub | Version control and source-code management |

---

## 7. Project Structure

The repository is organized into separate modules for the browser extension, backend, machine learning services, and frontend.

```text
cognio/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   └── routers/
│   │       ├── events.py
│   │       ├── adapt.py
│   │       ├── analytics.py
│   │       ├── retention.py
│   │       ├── solver.py
│   │       ├── learning.py
│   │       └── quiz_generation.py
│   │
│   ├── Dockerfile
│   └── requirements.txt
│
├── extension/
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   ├── learning.js
│   ├── options.html
│   ├── options.js
│   └── icons/
│       ├── icon16.png
│       ├── icon48.png
│       └── icon128.png
│
├── ml/
│   ├── Dockerfile
│   ├── Dockerfile.retrain
│   └── ...
│
├── frontend/
│   └── ...
│
├── docker-compose.yml
├── .env
├── .gitignore
└── README.md
```

*Note: This is the intended consolidated structure. Individual supporting files and model artifacts may vary depending on the current repository version.*

### Important Extension Files

**`manifest.json`**

Defines the Chrome Manifest V3 configuration, permissions, background service worker, content scripts, extension icons and settings page.

**`background.js`**

Acts as the communication layer between the browser extension and the backend. It handles screenshot capture and API requests for visual and learning features.

**`content.js`**

Injects the Cognio floating widget into supported webpages and provides the user interface for accessing its features.

**`learning.js`**

Collects behavioral learning signals, communicates with the widget, and initiates learning-analysis and adaptation requests.

**`options.html` and `options.js`**

Provide the extension settings interface for configuring the backend URL and beta access token.

---

## 8. Backend API Design

The FastAPI backend exposes REST endpoints for visual problem solving, quiz generation, behavioral analysis and adaptive learning.

### Learning API

The learning router uses the `/api/v1/learning` prefix.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/learning/analyze` | Analyze behavioral features and predict cognitive strain |
| POST | `/api/v1/learning/adapt` | Generate an alternative learning explanation |
| POST | `/api/v1/learning/feedback` | Submit learner feedback |
| POST | `/api/v1/learning/chat` | Handle contextual follow-up questions |
| GET | `/api/v1/learning/health` | Learning service health check |

### Visual AI API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/visual/solve` | Process a question image and generate a solution |
| POST | `/api/v1/visual-quiz/generate` | Generate a quiz from submitted content |

The visual endpoints accept multipart form-data requests containing image files and relevant contextual fields.

### General Backend

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health check |

Additional event, adaptation, analytics and retention routers are included in the backend architecture.

The exact request and response schemas are defined by the corresponding router implementations.

---

## 9. Cognitive Strain Detection — ML Workflow

One of Cognio's core components is its machine learning-based cognitive strain detection pipeline.

### How It Works

The system follows a behavioral feature extraction and prediction workflow.

```mermaid
flowchart TD
    A["Learner Interacts with Webpage"] --> B["Collect Behavioral Signals"]
    B --> C["Extract Structured Features"]
    C --> D["Send Request to FastAPI"]
    D --> E["ML Prediction Service"]
    E --> F["XGBoost Classifier"]
    F --> G["Predict Strain Category"]
    G --> H["Return Prediction"]
    H --> I["Extension Evaluates Assistance Flow"]
    I --> J["Learner Approval"]
    J --> K["Adaptive Explanation"]
```

### Why XGBoost?

XGBoost is a gradient-boosted decision-tree algorithm that combines multiple decision trees to produce predictions.

It is suitable for structured behavioral data because it can model relationships between different numerical and categorical input features.

Unlike a purely rule-based system, an XGBoost classifier learns decision patterns from training data.

Cognio uses the model for strain prediction rather than relying exclusively on manually defined rules.

### Prediction and Intervention

The predicted strain category is returned to the extension.

The extension uses the result to determine whether a learning-support intervention should be presented.

The intervention flow is designed to keep the learner in control of whether an alternative explanation is generated.

**Model evaluation:** The project has reported approximately 88% accuracy for the strain classification model in its development materials. This figure should be interpreted in the context of the training and evaluation dataset; it is not a guarantee of prediction accuracy for every learner or real-world situation.

---

## 10. Adaptive Learning Workflow

Cognio connects the behavioral analysis pipeline with the language-model-based explanation workflow.

### End-to-End Flow

1. A learner opens an educational webpage.
2. Cognio's content scripts initialize the learning companion.
3. The extension collects relevant interaction signals.
4. Behavioral features are submitted to the learning-analysis API.
5. The ML service predicts a strain category.
6. The extension evaluates the result and available intervention conditions.
7. A learner-facing prompt can be displayed.
8. The learner approves or requests an alternative explanation.
9. The backend generates an adapted explanation.
10. The learner can ask follow-up questions through the chatbot.

This creates a feedback-oriented learning experience in which behavioral analysis and AI-generated explanations work together.

---

## 11. Installation and Local Setup

The current demonstration setup runs the backend and machine learning services locally.

### Prerequisites

Install the following:

- Python 3.11 or a compatible version.
- Docker Desktop.
- Docker Compose.
- Google Chrome.
- Ollama.
- Git.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Jigyasa-d/cognio.git
cd cognio
```

### Step 2: Install Ollama

Install Ollama from:

https://ollama.com/

Download the required vision-language model:

```bash
ollama pull qwen2.5vl:3b
```

Start Ollama:

```bash
ollama serve
```

If Ollama is already running as a desktop application, a separate server command may not be necessary.

Verify the installed model:

```bash
ollama list
```

### Step 3: Configure Environment Variables

Create or update the `.env` file in the project root.

Example:

```env
OPENAI_API_KEY=your_openai_api_key
DEMO_DISABLE_CACHE=true
COGNIO_BETA_TOKEN=your_private_beta_token
```

The beta token is required when using the authenticated backend configuration.

Do not commit `.env` or expose API keys and access tokens publicly.

### Step 4: Start Docker Services

Run:

```bash
docker compose up -d --build
```

The Docker Compose configuration starts the following services:

| Service | Container | Port |
|---|---|---|
| ML Service | `cognio-ml` | 8001 |
| FastAPI Backend | `cognio-backend` | 8000 |
| Retraining Service | `cognio-retrain` | Internal |
| Frontend | `cognio-frontend` | 5500 |

Check running services:

```bash
docker compose ps
```

### Step 5: Verify Backend Availability

```bash
curl http://localhost:8000/health
```

Expected response:

```json
{
  "status": "ok"
}
```

### Step 6: Load the Chrome Extension

1. Open Google Chrome.
2. Navigate to `chrome://extensions`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the repository's `extension/` directory.
6. Confirm that Cognio appears in the installed extensions list.

### Step 7: Configure Extension Settings

Open the Cognio extension details and navigate to its options page.

For local development, use:

```text
Backend URL: http://localhost:8000
```

Enter the same beta access token configured in `.env`.

Save the settings and use the connection test to verify backend connectivity.

### Step 8: Start Using Cognio

Open an educational website and access the Cognio floating widget.

The available tabs and features depend on the extension version and backend configuration.

---

## 12. Running and Managing Services

### Start Services

```bash
docker compose up -d
```

### Rebuild the Backend

```bash
docker compose up -d --build backend
```

### View Backend Logs

```bash
docker compose logs -f backend
```

### View ML Service Logs

```bash
docker compose logs -f ml
```

### Stop Services

```bash
docker compose stop
```

### Stop and Remove Containers

```bash
docker compose down
```

Stopping containers does not delete the source code or model files stored outside the containers.

---

## 13. Backend Security and Privacy

Cognio includes a local beta configuration with backend access-token validation and request restrictions.

The intended protections include:

- Token-based authentication for supported beta API endpoints.
- Request rate limiting.
- Restrictions on supported API paths.
- Request-size checks.
- Limits on simultaneous AI requests.
- Environment-based secret configuration.

The extension's settings allow the backend URL and access token to be configured without hardcoding a temporary remote URL into the JavaScript source.

### Privacy Considerations

Cognio's functionality may involve processing webpage text, screenshots, behavioral interaction signals and learner-submitted questions.

Therefore:

- Users should understand what information is transmitted.
- Screenshot and page-content submission should be intentional and transparent.
- Access tokens and API keys should remain private.
- Sensitive personal information should not be submitted unnecessarily.
- Remote beta access should be restricted to authorized users.
- Data retention and logging practices should be reviewed before broader deployment.

Cognitive strain predictions are experimental learning-support indicators and should not be used as medical assessments.

---

## 14. Current Deployment Model

The current development and demonstration setup uses a locally hosted backend.

```text
Learner's Browser
       |
       v
Cognio Chrome Extension
       |
       v
FastAPI Backend (localhost:8000)
       |
       +----> XGBoost ML Service
       |
       +----> Ollama / Qwen2.5-VL
       |
       +----> External AI Integration
```

### Planned Remote Beta Deployment

Cloudflare Tunnel is being explored to expose the local backend through an HTTPS URL for limited testing by authorized users.

The proposed setup is:

```text
Friend's / Teacher's Laptop
           |
           v
Cognio Chrome Extension
           |
           v
Cloudflare HTTPS Tunnel
           |
           v
Developer's Local FastAPI Backend
           |
           +----> XGBoost
           |
           +----> Ollama
           |
           +----> External AI API
```

This approach allows testers to use the extension without installing Docker, Python, or Ollama on their own computers.

However, the developer's machine must remain powered on and connected to the internet, with the backend and model services running.

**Remote deployment is a planned beta stage and should not be interpreted as a permanent production deployment or public Chrome Web Store release.**

---

## 15. Limitations

The current prototype has several limitations that provide opportunities for future development.

1. **Local Backend Dependency:** The current demonstration environment relies on the developer's machine for backend and local model inference.
2. **Model Generalization:** Cognitive strain predictions depend on the quality and representativeness of the training data.
3. **Behavioral Interpretation:** Interaction patterns are indirect indicators and cannot conclusively establish a learner's cognitive state.
4. **Inference Latency:** Local vision-language inference can be resource-intensive, particularly on machines with limited memory or processing capacity.
5. **AI Response Variability:** Generated explanations and solutions may occasionally be inaccurate and should be reviewed.
6. **Platform Compatibility:** Browser restrictions and differences between educational websites may affect content extraction and interaction monitoring.
7. **Limited Real-World Evaluation:** Broader evaluation with diverse learners is necessary to assess usefulness, usability and model generalization.

---

## 16. Future Scope

Cognio can be extended in several directions.

### Infrastructure and Deployment

- Deploy the backend to a permanent cloud infrastructure.
- Replace temporary tunnel URLs with a stable API domain.
- Introduce individual user accounts and revocable access credentials.
- Implement production-grade authentication and rate limiting.
- Publish the extension through the Chrome Web Store.

### Machine Learning Improvements

- Improve behavioral feature extraction.
- Evaluate model generalization across different learner groups and websites.
- Perform more extensive validation of cognitive strain predictions.
- Explore personalized learning models.
- Improve model monitoring and retraining workflows.

### Adaptive Learning Improvements

- Provide more granular explanation styles.
- Support different levels of explanation complexity.
- Introduce learner-controlled adaptation preferences.
- Improve context retention across learning sessions.
- Explore multilingual learning assistance.

### User Experience

- Improve the floating widget interface.
- Add accessibility-focused interface customization.
- Expand supported educational website integrations.
- Introduce user-facing learning progress summaries.
- Conduct structured usability testing with students and educators.

---

## 17. Impact and Expected Benefits

Cognio explores how browser-based AI and machine learning can make digital learning more responsive to individual needs.

Its intended benefits include:

- Making learning assistance available across different educational websites.
- Reducing the need to switch between multiple independent learning tools.
- Providing alternative explanations when learners encounter difficulty.
- Supporting independent practice through generated quizzes.
- Making visual question solving more accessible.
- Exploring behavioral indicators as inputs for adaptive learning support.
- Keeping learners involved in decisions about when and how content is adapted.

The long-term goal is to move from static digital learning experiences toward more interactive and learner-centered environments.

---

## 18. Contributing

Contributions, suggestions and feedback are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit your changes with a descriptive message.
5. Submit a pull request.

Example:

```bash
git checkout -b feature/your-feature-name
git add .
git commit -m "feat: describe your change"
git push origin feature/your-feature-name
```

Please avoid committing environment files, access tokens, API keys, model credentials or private user data.

---

## 19. License

A license should be added to the repository before the project is distributed for reuse.

Until a license is selected and included, all rights remain reserved by the copyright holder. Refer to the repository for the current licensing status.

---

## 20. Acknowledgements

Cognio was developed as an exploration of AI-assisted education, machine learning-based behavioral analysis, and browser-based accessibility support.

The project brings together:

- Chrome Extension APIs and Manifest V3.
- FastAPI for backend development.
- XGBoost for structured machine learning.
- Ollama for local AI inference.
- Qwen2.5-VL for visual question understanding.
- Docker for service orchestration.

---

<p align="center">
  <strong>Cognio — Making Digital Learning More Adaptive, Accessible, and Learner-Centered.</strong>
</p>

<p align="center">
  Built with Python, Machine Learning, Generative AI, and Chrome Extension Technologies.
</p>

steps to run:
cd /Users/jigyasa/Vscode-me/cognio
ls
docker compose down
docker compose up -d --build

url: http://localhost:5500/test1.html
