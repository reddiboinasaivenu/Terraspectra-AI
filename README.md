<<<<<<< HEAD
# 🌱 TerraSpectra-AI

### Explainable Spectral Intelligence for Wheat Disease Detection

**Turning Hyperspectral Data into Explainable Agricultural Intelligence**

---

## 📌 Project Overview

TerraSpectra-AI is an AI-powered precision agriculture platform designed to detect fungal diseases and physiological stress in wheat crops using hyperspectral imaging and machine learning.

Unlike conventional RGB imaging techniques, which mainly capture visible colour changes, TerraSpectra-AI analyzes spectral information across Visible and Near-Infrared (VNIR) and Short-Wave Infrared (SWIR) wavelengths to identify subtle changes in crop reflectance.

The platform aims to support early disease detection, crop health monitoring, and explainable AI-based agricultural decision-making.

## 📅 Day 1 — Backend Development and FastAPI Setup

**Role:** Backend Developer

**Focus Area:** Backend Architecture and API Development

### 1. Objectives

The primary objective of Day 1 was to establish the backend foundation of TerraSpectra-AI using FastAPI. The work focused on preparing the application structure, defining API schemas, developing basic endpoints, and creating a foundation for future machine-learning model integration.

### 2. Tasks Planned

- **FastAPI Project Setup**
  - Initialize the backend project using Python and FastAPI.
  - Configure the application entry point.
  - Set up the required dependencies.
  - Configure Uvicorn for running the backend server.

- **API Structure and Schemas**
  - Design a modular backend architecture.
  - Organize API routes and application modules.
  - Create Pydantic schemas for request and response validation.
  - Define structured data formats for API communication.

- **Basic API Endpoints**
  - Develop initial REST API endpoints.
  - Configure HTTP request and response handling.
  - Prepare health-check and application-status endpoints.
  - Establish consistent JSON responses.

- **Future Model Prediction Endpoint**
  - Design an endpoint for future wheat disease predictions.
  - Prepare input schemas for spectral data.
  - Define the expected prediction response structure.
  - Plan integration between the backend API and trained machine-learning models.

### 3. Proposed Backend Architecture

```text
TerraSpectra-AI/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   │   └── routes.py
│   │   ├── schemas/
│   │   │   └── prediction.py
│   │   ├── services/
│   │   │   └── prediction_service.py
│   │   └── core/
│   │       └── config.py
│   │
│   └── requirements.txt
│
├── data/
├── models/
├── frontend/
└── README.md
```

### 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Pydantic | Data validation |
| Uvicorn | Backend server |
| JSON | Data exchange |
| Machine Learning | Future wheat disease prediction |

### 5. Proposed API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend welcome message |
| GET | `/health` | Check API health |
| POST | `/predict` | Future wheat disease prediction |
| GET | `/docs` | Interactive API documentation |

*Note: These endpoints represent the planned API design. Update them based on actual implementation.*

### 6. Expected Prediction Workflow

1. Receive hyperspectral input data through the API.
2. Validate incoming data using Pydantic schemas.
3. Pass the validated spectral information to the prediction service.
4. Process the input using the trained machine-learning model.
5. Return the predicted crop condition and relevant results as JSON.

### 7. Learning Outcomes

- Understood FastAPI application architecture.
- Learned REST API development concepts.
- Understood request and response validation.
- Learned modular backend project organization.
- Explored the integration of machine-learning models with backend services.

### 8. Next Steps

- Complete the initial API implementation.
- Test endpoints using Swagger UI and Postman.
- Develop spectral data validation.
- Integrate the trained wheat disease detection model.
- Implement prediction responses and error handling.

### 9. Conclusion

Day 1 established the backend development foundation for TerraSpectra-AI. The initial architecture, API structure, schema design, and future model integration approach provide a foundation for building a scalable and explainable wheat disease detection platform.

---

## 🚀 Project Vision

To transform hyperspectral agricultural data into actionable intelligence by combining AI-based disease detection, spectral analysis, and explainable predictions to support smarter farming decisions.
=======
# Terraspectra-AI
Early Detection of Fungal Blight in Wheat Using Hyperspectral Imaging &amp; Hybrid Deep Learning
>>>>>>> ff05d31591d6b1ea67f706f380ac6228b8735008


## 📅 Day 1 — Backend Development & FastAPI Project Setup

**Role:** Backend Developer  
**Technology Stack:** Python, FastAPI, Pydantic, Uvicorn

### 1. Project Overview

The primary objective of Day 1 was to establish the backend foundation using FastAPI. The work focused on creating a structured backend application, defining API schemas, developing basic REST API endpoints, and preparing the architecture for future machine-learning model predictions.

### 2. Tasks Completed

- **FastAPI Project Setup**
  - Initialized the FastAPI backend project using Python.
  - Configured the application entry point.
  - Set up the development environment and required dependencies.
  - Configured Uvicorn as the ASGI server.

- **API Structure and Schemas**
  - Designed a modular backend folder structure.
  - Organized API routes, request handling, and response models.
  - Created Pydantic schemas for request validation.
  - Established a structured approach for managing API data.

- **Basic API Development**
  - Prepared basic REST API endpoints.
  - Implemented HTTP request handling.
  - Added structured JSON responses.
  - Prepared endpoints for backend health checks and application status.

- **Future Model Prediction Endpoint**
  - Designed the initial API structure for machine-learning predictions.
  - Planned request and response schemas for model inputs and outputs.
  - Prepared the integration approach for connecting a trained model with the FastAPI backend.
  - Established a foundation for future prediction services.

### 3. Suggested Project Structure

```text
backend/
│
├── app/
│   ├── main.py
│   ├── api/
│   │   └── routes.py
│   ├── schemas/
│   │   └── prediction.py
│   ├── services/
│   │   └── prediction_service.py
│   └── core/
│       └── config.py
│
├── requirements.txt
└── README.md
```

### 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Pydantic | Request and response validation |
| Uvicorn | Running the backend server |
| JSON | API data exchange |

### 5. Expected API Endpoints

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/health` | Check backend status |
| POST | `/predict` | Future model prediction integration |

*Note: These are proposed endpoint designs. Update this section according to the endpoints actually implemented.*

### 6. Challenges and Learning Outcomes

- Understood the fundamentals of FastAPI application development.
- Learned how to organize backend modules and API routes.
- Understood request validation using Pydantic.
- Gained knowledge of REST API architecture.
- Learned how backend services can communicate with machine-learning models.

### 7. Current Status

The initial backend development plan and application structure were established. The API foundation was prepared for further development, including model integration and prediction functionality.

### 8. Next Steps

- Complete and test the API endpoints.
- Implement detailed request and response validation.
- Develop the prediction service.
- Integrate the trained machine-learning model.
- Test API functionality using Swagger UI and Postman.

### 9. Conclusion

Day 1 focused on establishing the backend development foundation using FastAPI. The project architecture, API organization, schema design, and future prediction integration approach were planned to support scalable backend development in the upcoming stages.

## 📅 Day 3 — Frontend Development

**Project:** TerraSpectra AI – Precision Agriculture & Crop Disease Detection  
**Module:** Frontend Development  
**Focus:** React Dashboard Development

### 1. Objective

The main objective of Day 3 was to begin frontend development by setting up the React application and designing a user-friendly dashboard for displaying crop disease prediction results, spectral analysis graphs, and machine learning model outputs.

### 2. Tasks Performed

**1. React Project Setup**
- Set up the frontend development environment using React.
- Organized the project structure for better code management.
- Prepared the application for reusable component development.
- Established the foundation for integrating frontend components with backend services.

**2. Dashboard Layout Design**
- Designed the initial dashboard structure.
- Planned a clean and user-friendly interface.
- Organized dashboard sections for displaying crop analysis information.
- Created a layout suitable for presenting disease detection and prediction results.

**3. Disease Prediction Components**
- Planned reusable React components for displaying disease prediction results.
- Structured result sections to present detected crop diseases.
- Prepared the interface for displaying prediction labels and confidence scores.
- Designed result components to make crop health information easier to understand.

**4. Spectral Graphs and Model Results**
- Added dashboard sections for spectral reflectance visualization.
- Planned graph components for analyzing Visible and Near-Infrared (VNIR) spectral data.
- Prepared sections for displaying Short-Wave Infrared (SWIR) analysis.
- Organized model result sections for presenting AI-based crop health predictions.

### 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend application development |
| JavaScript | Application functionality |
| HTML5 | Dashboard structure |
| CSS3 | Dashboard styling |
| Git & GitHub | Version control |

### 4. Expected Dashboard Modules

- **Dashboard Overview:** Displays overall crop health information.
- **Disease Prediction:** Presents detected crop diseases and prediction results.
- **Spectral Analysis:** Displays spectral reflectance graphs.
- **Model Results:** Presents machine learning prediction outputs.
- **Analysis Interface:** Provides a structured view of crop assessment information.

### 5. Outcome

The Day 3 activities focused on establishing the frontend development foundation for TerraSpectra AI. The React project structure and dashboard design requirements were prepared, with dedicated sections planned for disease prediction, spectral visualization, and machine learning results.

### 6. Next Steps

- Complete the dashboard UI components.
- Implement interactive spectral graphs.
- Integrate backend APIs with the React frontend.
- Connect disease prediction results to the dashboard.
- Improve dashboard responsiveness and user experience.

**Status:** Frontend development foundation and dashboard planning.

### Day 4: SWIR Coordinate Orientation Analysis

#### Objective
The objective of this task is to analyze the SWIR (Short-Wave Infrared) hyperspectral image and verify the correct orientation of leaf pixel coordinates. This helps ensure accurate identification and extraction of leaf regions from hyperspectral images for further spectral analysis and disease prediction.

#### Tasks Performed
- Loaded the SWIR hyperspectral image using the Spectral Python library.
- Read the hyperspectral image from the `.hdr` file.
- Calculated the mean intensity across all spectral bands to generate a 2D grayscale background image.
- Loaded leaf pixel coordinates from the CSV file using Pandas.
- Tested two coordinate orientations:
  - **Orientation 1:** X = Column and Y = Row.
  - **Orientation 2:** X = Row and Y = Column.
- Plotted leaf coordinates over the grayscale SWIR image using Matplotlib.
- Compared both orientations to identify the correct coordinate alignment.
- Saved the coordinate orientation comparison image for further analysis.

#### Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Spectral Python

#### Input Files
- `data/raw/SWIR_sample/01_D.hdr` – SWIR hyperspectral image.
- `data/raw/SWIR_sample/01_D_leaf1.csv` – Leaf pixel coordinate data.

#### Output Files
- `data/processed/SWIR_coordinate_orientation_comparison.png` – Visualization comparing both coordinate orientations.

#### Implementation Details
1. Imported the required Python libraries.
2. Loaded the SWIR hyperspectral image using `open_image()`.
3. Generated a grayscale image by calculating the mean across spectral bands.
4. Read the leaf coordinates from the CSV file.
5. Visualized the coordinates using two different orientation approaches.
6. Compared the visual outputs to check coordinate alignment.
7. Exported the comparison visualization at 300 DPI.

#### Expected Outcome
The coordinate orientation comparison helps determine how the leaf coordinates align with the SWIR image. Correct coordinate alignment is important for accurate leaf-region extraction and reliable hyperspectral data processing.

#### Conclusion
Successfully implemented a SWIR coordinate orientation comparison workflow. Both coordinate arrangements were visualized and saved for evaluation. This analysis supports the next stages of hyperspectral preprocessing, leaf-region extraction, spectral feature analysis, and crop disease prediction.


## 📅 Day 4 – Backend API Setup and Frontend Integration Preparation

### 🎯 Objective
To establish the backend API infrastructure using FastAPI, prepare request and response schemas, develop a mock prediction endpoint, and create the React dashboard interface. The objective is to prepare the system for future integration with the actual hyperspectral disease prediction model.

### ✅ Tasks Completed / Planned Development

**1. FastAPI Backend Setup**
- Set up the FastAPI application.
- Configure and run the backend server locally.
- Create a `/health` endpoint to verify server availability.
- Test the health-check functionality.

**2. API Data Format and Schemas**
- Prepare `schemas.py` using Pydantic request and response models.
- Draft example API request and response formats.
- Keep the schemas provisional until the model input and output specifications are confirmed by Sanjana.
- Ensure agreement on field names and data types before integration.

**3. Mock Prediction Endpoint**
- Create a temporary `/predict` API endpoint.
- Return sample prediction responses using clearly labelled mock values.
- Use mock data only for frontend development and testing.
- Ensure mock predictions are not presented as actual model predictions.

**4. React Dashboard Development**
- Set up the React frontend.
- Design the main dashboard layout.
- Develop reusable UI components.
- Display sample prediction responses using mock data.
- Prepare the dashboard for future backend and model integration.

**5. Hyperspectral Image Tiling Test**
- Develop an independent test to divide a sample array into smaller tiles.
- Test the reconstruction process by combining the generated tiles.
- Verify that the reconstructed output matches the original sample array.
- Document the input, tiling process, and reconstructed output.

**6. Future Model Integration**
- Prepare the API and dashboard for integration with the actual hyperspectral disease prediction model.
- Plan to replace mock responses with real model predictions once the model is ready.
- Coordinate with Sanjana to confirm the model input shape, band order, preprocessing requirements, class labels, and output format.

### 🛠️ Technologies and Tools
- **Python** – Backend development.
- **FastAPI** – REST API development.
- **Pydantic** – Request and response validation.
- **React.js** – Frontend dashboard development.
- **NumPy** – Hyperspectral array and tiling operations.
- **Mock Data** – Temporary API and dashboard testing.

### 📦 Expected Deliverables
- FastAPI backend server with a working `/health` endpoint.
- Pydantic request and response schemas with documented examples.
- Mock `/predict` endpoint with clearly labelled sample values.
- React dashboard displaying sample API responses.
- Independent hyperspectral image tiling and reconstruction test.
- README documentation explaining backend and frontend installation and execution.

### ⚠️ Dataset and Project Scope Considerations
- The currently inspected sample contains controlled wheat-leaf hyperspectral imagery with VNIR/SWIR measurements.
- Satellite scenes, field boundaries, GPS coordinates, and GeoTIFF georeferencing have not yet been confirmed.
- GIS features should initially use sample arrays or clearly labelled mock coordinates.
- Real farm maps, acreage calculations, and georeferenced risk maps must not be claimed as functional until supported by the dataset.
- Mock heatmaps are only UI demonstrations and do not establish disease detection or model accuracy.
- The three-week early-warning claim requires suitable time-based data and validation before it can be presented as proven.

### 🔄 Integration Workflow
The planned integration flow is:

`Input → API → Model → Prediction Response → React Dashboard`

- Coordinate with Sanjana to finalize model input and output specifications.
- Share the proposed API request and response examples before finalizing the endpoint.
- Agree on field names and data types.
- Replace mock data with actual model outputs after model integration.
- Test the complete end-to-end workflow.

### 📌 Current Status
Backend API preparation, frontend dashboard development, mock prediction testing, and tiling validation are the planned development activities for this stage. Final model integration depends on confirmation of the actual model specifications.

### 🚀 Next Steps
- Finalize API schemas with the model specifications.
- Connect the actual hyperspectral prediction model.
- Replace mock prediction responses with real model outputs.
- Integrate the backend API with the React dashboard.
- Perform end-to-end testing and validate prediction results.


## Day 5 — GIS Integration Planning and Dashboard Development

### Objective
To prepare the TerraSpectra-AI application for future GIS integration by developi
ng an API and dashboard that can support hyperspectral sample data, mock coordinates, and visualization components without assuming that geospatial data is already available.

### Work Completed

**1. Dataset Assessment**
- Reviewed the available controlled wheat-leaf hyperspectral sample.
- Identified that the current sample contains VNIR/SWIR spectral measurements.
- Recognized that satellite imagery, field boundaries, GPS coordinates, and GeoTIFF georeferencing have not yet been confirmed.
- Identified the need to keep hyperspectral data processing separate from future GIS integration.

**2. API Development Planning**
- Prepared the API architecture to support sample arrays and future geospatial inputs.
- Planned structured request and response formats for data exchange between the backend and frontend.
- Prepared the integration approach for disease prediction results and visualization data.
- Kept mock responses separate from actual model predictions.

**3. Dashboard and GIS Visualization Planning**
- Planned dashboard components for displaying hyperspectral analysis results.
- Prepared the approach for visualizing sample coordinates.
- Considered mock heatmaps for demonstrating the future GIS interface.
- Designed the integration approach for future farm-level risk visualization.

**4. Data Integrity and Validation**
- Ensured that mock coordinates are clearly identified as demonstration data.
- Avoided presenting mock heatmaps as actual disease detection results.
- Identified the need for suitable geospatial datasets before implementing real farm mapping and acreage calculations.
- Recognized that disease prediction accuracy requires independent model validation.

### Important Project Limitations
- The current sample is a controlled wheat-leaf hyperspectral image, not a confirmed satellite dataset.
- Real farm boundaries and acreage calculations are not yet supported by verified geospatial data.
- Mock heatmaps are UI demonstrations and do not demonstrate actual disease detection.
- The three-week early-warning objective remains a project goal and has not been scientifically validated.

### Next Steps
- Complete backend API integration.
- Connect the React dashboard with the backend.
- Test API responses using sample arrays and clearly labelled mock coordinates.
- Integrate verified GPS, satellite, or GeoTIFF data when available.
- Develop and validate geospatial disease-risk visualization using appropriate datasets.
- Evaluate early-warning performance using suitable time-based observations.

### Current Status
GIS integration planning and dashboard preparation are in progress. The application is being designed to support future geospatial capabilities while maintaining a clear distinction between demonstration features and validated model outputs.


## 📅 Day 6 — Integration Preparation

### Objective
Prepare the frontend and backend components for machine learning model integration by using temporary sample data, defining API input/output formats, organizing the project code, and maintaining the development work in GitHub.

### Tasks Completed

**1. Temporary Sample Data Integration**
- Used temporary sample data to test the application while the actual machine learning model is under development.
- Prepared sample input values and mock prediction responses for testing.
- Ensured that temporary data is clearly identified as mock data and not actual model predictions.
- Designed the application to support future integration with the trained machine learning model.

**2. API Input and Output Coordination**
- Reviewed the API requirements for communication between the frontend and backend.
- Planned the request and response formats required for machine learning predictions.
- Identified the input parameters required by the prediction API.
- Discussed the expected response structure to ensure compatibility between frontend and backend components.
- Kept the API format flexible until the final model input and output specifications are confirmed.

**3. Code Organization**
- Organized the project files and folders for better maintainability.
- Separated frontend components, backend API logic, sample data, and supporting files.
- Maintained a modular development structure to simplify future modifications.
- Prepared the existing codebase for machine learning model integration.

**4. GitHub Repository Management**
- Reviewed the completed development work.
- Prepared the updated project files for version control.
- Used Git to track project changes and maintain the development history.
- Prepared the completed work for pushing to the GitHub repository.

### Technical Implementation

| Component | Description |
|---|---|
| Sample Data | Temporary mock input and prediction values |
| API Integration | Planned request and response structures |
| Frontend | Prepared for API response integration |
| Backend | Organized API logic for future model connection |
| Code Structure | Modular and maintainable project organization |
| GitHub | Version control and project updates |

### Current Status
- Temporary sample data is available for integration testing.
- API input and output formats are under coordination.
- Project code is organized for future integration.
- The application structure is prepared for connecting the actual machine learning model.

### Next Steps
- Confirm the final API input and output formats with the machine learning team.
- Integrate the trained machine learning model when it becomes available.
- Replace temporary mock responses with actual model predictions.
- Test frontend and backend communication.
- Validate prediction responses and handle API errors.
- Push the remaining completed changes to GitHub.

### Conclusion
Day 6 focused on preparing the project for machine learning integration. Temporary sample data and planned API structures help frontend and backend development continue without waiting for the final model. The organized codebase will make future integration, testing, and maintenance easier.


## Day 7 – Model Endpoint Integration & End-to-End Testing

### 1. Objective
The main objective of Day 7 was to connect the machine learning model endpoint with the TerraSpectra frontend and backend, display prediction results, improve dashboard clarity, and test the complete application workflow using sample inputs.

### 2. Work Completed

**1. Model Endpoint Integration**
- Connected the model prediction endpoint with the backend API.
- Established communication between the frontend, backend, and machine learning service.
- Prepared sample input data to verify the prediction workflow.
- Ensured that prediction responses could be received and processed by the backend.

**2. Prediction Results Display**
- Integrated prediction results into the frontend dashboard.
- Displayed model outputs in a clear and understandable format.
- Organized prediction information to improve readability.
- Added appropriate loading and result-handling states.

**3. Error Handling**
- Added basic error handling for API requests.
- Handled invalid inputs and missing data.
- Managed model endpoint connection failures.
- Added meaningful error messages to help users understand problems.
- Improved the handling of unsuccessful API responses.

**4. Frontend and Backend Integration**
- Connected frontend components with backend API routes.
- Verified request and response communication.
- Checked that sample inputs were correctly passed to the backend.
- Ensured that prediction results were returned to the dashboard.

**5. Dashboard Improvements**
- Improved the dashboard layout and presentation.
- Organized prediction outputs into clear sections.
- Improved labels, spacing, and result visibility.
- Focused on making the interface easier to understand and use.

### 3. API Testing

Performed basic API testing to verify the integration.

Testing activities included:
- Checking whether the backend API was accessible.
- Sending sample prediction requests.
- Verifying request payload formats.
- Checking prediction responses.
- Testing invalid and incomplete input scenarios.
- Checking error responses when the model endpoint was unavailable.

### 4. End-to-End Workflow Testing

Tested the complete application workflow using sample inputs.

**Workflow:**

User Input → Frontend Dashboard → Backend API → Model Endpoint → Prediction Response → Frontend Results Display

The testing focused on:
- Successful data submission.
- Correct communication between frontend and backend.
- Model endpoint response handling.
- Displaying prediction results.
- Handling API errors and unexpected responses.

### 5. Challenges and Solutions

| Challenge | Solution |
|---|---|
| Model endpoint communication | Verified API request and response formats |
| Invalid sample inputs | Added basic input validation |
| API connection failures | Implemented error handling |
| Unclear prediction presentation | Improved dashboard organization |
| Integration issues | Tested frontend and backend communication |

### 6. Outcome

Day 7 focused on completing the frontend/backend integration and connecting the model prediction workflow. Basic API testing and end-to-end testing were performed using sample inputs. Error handling and dashboard improvements were also addressed to make the application more reliable and user-friendly.

**Note:** Until the actual machine learning model is fully available, clearly labelled sample or mock predictions should be used for testing rather than presenting them as real model outputs.

### 7. Next Steps
- Integrate the finalized machine learning model.
- Verify predictions using actual model outputs.
- Perform more detailed API testing.
- Improve prediction visualizations.
- Continue dashboard optimization.
- Prepare the application for final testing and deployment.


## 📅 Day 8 — FastAPI Backend Setup and API Development

### Tasks Completed

- Set up the FastAPI project environment to develop the backend API for the EconoCausal-DML application.
- Created the required API folder structure to organize backend components, routes, and application logic.
- Designed and prepared Pydantic schemas to define API request and response data formats.
- Developed basic API endpoints to support backend communication and application functionality.
- Prepared a dedicated prediction endpoint for future integration with the machine learning and Double Machine Learning models.
- Organized the backend code to support future model integration and frontend communication.

### Backend Development

- Initialized the FastAPI application.
- Created the main application entry point.
- Structured API routes and schema definitions.
- Prepared request validation and response handling.
- Established the foundation for connecting the prediction model with the backend.

### API Preparation

- Designed the API structure for handling incoming prediction requests.
- Prepared input and output schemas for consistent data exchange.
- Created a prediction endpoint structure that can receive input data and return prediction results after model integration.
- Kept the prediction functionality ready for future machine learning model integration.

### Current Status

- FastAPI backend project structure prepared.
- API schemas and endpoint structure established.
- Basic API development completed.
- Future model prediction integration is ready for the next development stage.

### Next Steps

- Connect the trained machine learning model to the FastAPI backend.
- Implement actual prediction logic in the prediction endpoint.
- Test API requests and responses using sample inputs.
- Integrate the backend API with the React frontend dashboard.
- Handle errors and validate the complete prediction workflow.


## Day 9: Dashboard Development, API Integration & Model Evaluation

### 1. Dashboard Development
- Developed the main dashboard components to display model predictions and results.
- Created a user-friendly interface to present important information clearly.
- Organized dashboard elements for better visualization and easy navigation.
- Added components to display prediction outputs and evaluation results.

### 2. Frontend and Backend Integration
- Connected the frontend application with the backend API.
- Used temporary test responses to verify communication between frontend and backend.
- Tested API requests and responses to ensure proper data exchange.
- Coordinated and finalized the expected model API input and output formats.
- Prepared the integration structure for connecting the final machine learning model.

### 3. Model Evaluation
- Evaluated the machine learning model using suitable held-out test data.
- Generated a confusion matrix to analyze correct and incorrect predictions.
- Calculated important classification performance metrics:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
- Analyzed the evaluation results to understand the model's performance and reliability.

### 4. Model Explainability
- Explored suitable explainability techniques to understand model predictions.
- Examined the contribution of input features to the prediction results.
- Considered explainability methods such as SHAP or feature importance to improve model transparency.

### 5. Testing and Validation
- Tested the dashboard components with sample API responses.
- Verified frontend and backend communication.
- Checked the display of prediction results and evaluation metrics.
- Identified areas for further improvements in dashboard usability and model performance.

### 6. Outcome
- Completed the initial development of the main dashboard components.
- Established frontend and backend communication using test responses.
- Defined the expected model API input and output structure.
- Evaluated the machine learning model using appropriate performance metrics.
- Explored model explainability to improve transparency and interpretability.

### 7. Next Steps
- Integrate the final trained machine learning model with the backend API.
- Improve dashboard visualizations and prediction displays.
- Perform additional testing with real-world data.
- Optimize model performance based on evaluation results.


## 📅 Day 10 — FastAPI Backend and React Frontend Structure

**Project:** TerraSpectra-AI  
**Role:** Backend & Frontend Development  
**Phase:** Software Development and API Integration  
**Status:** Initial Structure and Mock API Setup

### 1. Objective

The main objective of Day 10 was to establish the software architecture for the TerraSpectra-AI project by setting up the FastAPI backend, defining Pydantic schemas, creating basic API endpoints, and organizing the React frontend.

Mock prediction responses were used to support frontend development until the actual machine learning model becomes available for integration.

### 2. Tasks Completed

- Established the initial FastAPI backend project structure.
- Created separate modules for API routes, schemas, and application configuration.
- Implemented Pydantic schemas for validating incoming prediction requests.
- Created basic API endpoints for health monitoring and prediction requests.
- Prepared a mock prediction response for frontend testing.
- Initialized the React frontend project structure.
- Organized frontend components and service files for API communication.
- Prepared the frontend to display prediction results and model information.
- Maintained separation between backend API logic and frontend UI components.

### 3. FastAPI Backend Structure

The backend was organized into modular components to improve maintainability and future model integration.

**Proposed directory structure:**

```text
backend/
│
├── app/
│   ├── main.py
│   ├── schemas.py
│   ├── config.py
│   │
│   ├── routes/
│   │   ├── health.py
│   │   └── predict.py
│   │
│   └── services/
│       └── prediction_service.py
│
├── requirements.txt
└── README.md
```

**Backend components:**

- `main.py` – Initializes the FastAPI application.
- `schemas.py` – Defines Pydantic request and response models.
- `config.py` – Manages application configuration.
- `health.py` – Handles API health-check requests.
- `predict.py` – Handles prediction API requests.
- `prediction_service.py` – Contains the prediction service logic and temporary mock responses.

### 4. API Endpoints

The following basic endpoints were prepared:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check backend status |
| POST | `/predict` | Process prediction requests |

**Health Check Response:**

```json
{
  "status": "healthy",
  "message": "TerraSpectra API is running"
}
```

**Mock Prediction Response:**

```json
{
  "disease": "Leaf Blight",
  "prediction": "Mock Prediction",
  "confidence": 0.92,
  "risk_level": "High",
  "model_status": "Not Integrated"
}
```

*Note: The prediction values above are illustrative mock data, not actual model predictions or validated confidence scores.*

### 5. Pydantic Schema Implementation

Pydantic schemas were planned to validate API input and standardize output formats.

**Request Schema:**
- Sample identifier
- Spectral reflectance values
- Input data validation

**Response Schema:**
- Predicted disease category
- Prediction status
- Confidence field
- Risk classification
- Model integration status

This provides a consistent data exchange format between the React frontend and FastAPI backend.

### 6. React Frontend Structure

The React application was organized into reusable components to support future dashboard development.

**Proposed directory structure:**

```text
frontend/
│
├── src/
│   ├── components/
│   │   ├── Dashboard.jsx
│   │   ├── PredictionCard.jsx
│   │   └── SpectralChart.jsx
│   │
│   ├── pages/
│   │   └── Home.jsx
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
└── index.html
```

**Frontend responsibilities:**

- Organize the main dashboard layout.
- Display disease prediction information.
- Prepare reusable prediction result components.
- Establish API communication with FastAPI.
- Prepare spectral visualization components.
- Display mock results during backend development.

### 7. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| Pydantic |


# TerraSpectra-AI
### Explainable Spectral Intelligence for Wheat Disease Detection

TerraSpectra-AI is a smart agriculture project that explores wheat disease and crop-health analysis using hyperspectral imaging and Artificial Intelligence (AI).

The project combines hyperspectral data analysis, a FastAPI backend, and a React frontend dashboard to make wheat-leaf spectral information easier to visualize and interpret.

**Developer Role:** Frontend & Backend Developer  
**Developer:** Sai Venu Reddiboina  
**Technologies:** React.js, JavaScript, Python, FastAPI, REST API

---

## Project Overview

The main objective of TerraSpectra-AI is to explore how VNIR/SWIR hyperspectral information can help identify changes in wheat-leaf conditions.

The platform provides a dashboard for exploring sample datasets, SWIR image visualization, leaf coordinates, spectral graphs, and AI prediction results when model integration is available.

## Technology Stack

### Frontend Development
- React.js
- JavaScript
- HTML5
- CSS3
- Responsive UI Design
- Data Visualization

### Backend Development
- Python
- FastAPI
- REST APIs
- Pydantic
- Data Validation
- Error Handling

---

## Frontend Development

The frontend is designed to provide a simple and user-friendly dashboard for exploring hyperspectral data.

### Dashboard Modules
- **Dashboard Overview:** Displays project information and analysis summaries.
- **Dataset Overview:** Provides information about available sample datasets.
- **SWIR Image Visualization:** Displays hyperspectral SWIR sample images.
- **Leaf Coordinate Verification:** Displays leaf coordinates for inspection.
- **Spectral Analysis:** Provides spectral curves and wavelength visualization.
- **Prediction Results:** Designed to display model predictions and confidence values when available.
- **Explainable AI:** Prepared for displaying important spectral bands and model explanations after integration.

## Backend Development

The backend is developed using Python and FastAPI to provide structured REST API services.

### Backend Modules
- FastAPI application setup and configuration.
- Health-check endpoint (`GET /health`).
- Prediction endpoint structure (`POST /predict`).
- Pydantic schemas for request and response validation.
- Input data validation.
- API error handling and structured responses.
- Preparation for trained AI model integration.
- Future support for batch prediction processing.

## System Architecture

```text
       Hyperspectral Dataset
                |
                v
       React Frontend Dashboard
                |
                v
          FastAPI Backend
                |
         Input Validation
                |
                v
        AI Model Integration
                |
                v
        Prediction Results
                |
                v
       Dashboard Visualization
```

---

## Day 11 – Frontend & Backend Development

**Role:** Frontend and Backend Developer

### Tasks and Development Activities

1. Continued development of the TerraSpectra-AI frontend dashboard.
2. Organized dashboard sections for dataset information and spectral visualization.
3. Worked on integrating frontend components with backend API services.
4. Reviewed the FastAPI backend structure and API communication workflow.
5. Prepared request and response schemas for prediction API integration.
6. Focused on input validation and API error-handling requirements.
7. Reviewed the workflow for connecting the AI model with the prediction endpoint.
8. Maintained a modular project structure for future development.

### Technical Progress

- React dashboard development.
- FastAPI backend architecture.
- REST API communication planning.
- Prediction endpoint preparation.
- Dataset visualization workflow.
- AI model integration readiness.

### Current Project Status

The frontend and backend software components are being developed to support the hyperspectral analysis workflow. Real AI model integration and scientific validation remain dependent on the trained model and evaluation results.

---

## Future Development

- Complete frontend and backend integration.
- Connect the trained machine learning model.
- Implement real-time prediction using validated model outputs.
- Add batch processing for multiple spectral samples.
- Integrate explainable AI and spectral band importance.
- Improve dashboard performance and responsiveness.
- Perform API and end-to-end testing.
- Add geospatial visualization when properly georeferenced data becomes available.

## Project Limitations

- Current sample data focuses on controlled wheat-leaf hyperspectral measurements.
- Model performance metrics must be established through proper evaluation.
- Early disease detection capabilities require experimental validation.
- Field-level maps require verified GPS coordinates and georeferenced datasets.
- Demonstration or mock predictions must not be treated as validated AI results.

---

## Developer Information

**Name:** Sai Venu Reddiboina  
**Department:** Computer Science and Engineering  
**Role:** Frontend & Backend Developer  
**Project:** TerraSpectra-AI

### Conclusion

TerraSpectra-AI aims to connect hyperspectral data analysis with an interactive web platform. My responsibility is to develop the frontend dashboard and backend API services, creating a structured software foundation for future AI model integration and explainable wheat disease analysis.

**Turning Hyperspectral Data into Explainable Agricultural Intelligence.**


## Day 12 – Frontend Development and Dashboard Design

### Objective
To develop the frontend interface of TerraSpectra-AI using React.js and design an interactive dashboard for wheat disease detection, spectral visualization, and machine learning model results.

### Tasks and Implementation

**1. React Project Setup**
- Set up the React.js frontend development environment.
- Organized the frontend project structure.
- Created reusable components for dashboard development.
- Prepared the application for backend API integration.

**2. Dashboard Layout Design**
- Designed the main TerraSpectra-AI dashboard.
- Created a user-friendly interface for smart farming and wheat crop monitoring.
- Organized different dashboard sections for data visualization and prediction information.
- Prepared a responsive dashboard layout.

**3. Disease Prediction Results**
- Created components for displaying wheat disease prediction information.
- Designed result cards for disease classification.
- Prepared sections to display prediction status and confidence values.
- Structured the interface to receive prediction responses from the FastAPI backend.

**4. Spectral Graph Visualization**
- Added a dedicated section for spectral graph visualization.
- Prepared graph layouts for wavelength and reflectance values.
- Designed visualization areas to understand spectral patterns in wheat leaf samples.
- Prepared the interface for hyperspectral dataset integration.

**5. Machine Learning Model Results**
- Designed a separate dashboard section for model results.
- Prepared result panels for model evaluation metrics.
- Organized visualization areas for accuracy, precision, recall, and F1-score.
- Prepared the frontend for future explainable AI integration.

### Technologies Used
- React.js
- JavaScript
- HTML5
- CSS3
- React Components
- FastAPI (backend integration)

### Expected Deliverables
- React-basedgit 


# 🌾 TerraSpectra-AI
### Explainable Spectral Intelligence for Wheat Disease Detection

TerraSpectra-AI is a smart agriculture project designed to support wheat disease detection and crop-health monitoring using hyperspectral imaging and Artificial Intelligence.

The project analyzes VNIR/SWIR spectral information to explore differences in wheat leaf conditions and provides a web-based dashboard for visualizing spectral data and prediction results.

## 🚀 Day 13 – FastAPI Backend Development

### 1. Objective

The main objective of Day 13 was to develop and establish the FastAPI backend application for TerraSpectra-AI.

The backend provides REST API endpoints for health monitoring, prediction requests, input validation, and future integration with the trained machine learning model.

### 2. Tasks and Development Activities

**FastAPI Application Setup**
- Created the FastAPI backend application.
- Configured the application entry point.
- Prepared the backend environment and dependencies.
- Verified that the application starts correctly.

**Health Check API**
- Implemented a `GET /health` endpoint.
- Added a simple status response to verify backend availability.
- Prepared the endpoint for application health monitoring.

**Pydantic Schema Development**
- Created `schemas.py` for request and response validation.
- Defined structured input and output formats.
- Used Pydantic models to maintain consistent API communication.

**Prediction API Development**
- Prepared a `POST /predict` endpoint.
- Implemented an initial sample/mock prediction response.
- Structured the response for future machine learning model integration.
- Ensured that mock predictions are clearly identified as demonstration outputs.

**Input Validation and Error Handling**
- Added validation for incoming prediction data.
- Prepared understandable error responses for invalid inputs.
- Improved API reliability and consistency.

### 3. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks backend status |
| POST | `/predict` | Processes prediction requests |

### 4. Technologies Used

- Python
- FastAPI
- Pydantic
- Uvicorn
- REST API
- JSON

### 5. Backend Project Structure

```text
backend/
│
├── main.py
├── schemas.py
├── requirements.txt
│
└── README.md
```

### 6. API Testing

The backend endpoints can be tested using FastAPI Swagger UI.

**Swagger Documentation:**

```text
http://127.0.0.1:8000/docs
```

**Health Check:**

```http
GET /health
```

**Prediction Request:**

```http
POST /predict
```

### 7. Future Model Integration

The prediction endpoint is being prepared for integration with Sanjana's trained machine learning model.

The planned integration includes:

- Connecting the trained wheat disease detection model.
- Passing validated spectral input data to the model.
- Receiving prediction results in the agreed output format.
- Returning prediction labels and confidence values when supported by the model.
- Connecting backend prediction results with the React dashboard.

### 8. Current Development Status

- FastAPI backend application structure prepared.
- Health-check endpoint planned/implemented.
- Pydantic request and response schemas prepared.
- Prediction endpoint prepared with demonstration output.
- Input validation and error handling addressed.
- Real model integration remains a subsequent development


## Day 14 — FastAPI Backend Development and API Validation

### Objective
To develop and validate the TerraSpectra-AI backend using FastAPI, establish structured API communication, and prepare the prediction endpoint for future machine learning model integration.

### Tasks and Development Activities

#### 1. FastAPI Application Setup
- Created the FastAPI backend application.
- Configured the main application entry point.
- Prepared the backend environment and required dependencies.
- Verified that the application starts successfully.

#### 2. Health Check API
- Implemented a `GET /health` endpoint.
- Added a status response to verify backend availability.
- Prepared the endpoint for monitoring application health.

#### 3. Pydantic Schema Development
- Created `schemas.py` to manage request and response validation.
- Defined structured input and output formats.
- Used Pydantic models to maintain consistent communication between the frontend and backend.

#### 4. Prediction API Development
- Prepared a `POST /predict` endpoint.
- Implemented an initial sample/mock prediction response.
- Structured the API response


# TerraSpectra-AI – Day 16 Development Report

## Tasks and Development Activities

### 1. FastAPI Application Setup

- Created the FastAPI backend application.
- Configured the main application entry point.
- Prepared the backend environment and required dependencies.
- Verified that the application starts successfully.

### 2. Health Check API

- Implemented a `GET /health` endpoint.
- Added a status response to verify backend availability.
- Prepared the endpoint for monitoring application health.
- Verified backend availability through the health check API.

### 3. Pydantic Schema Development

- Created Pydantic models for structured data validation.
- Defined request and response data structures.
- Added validation rules to ensure that incoming API data follows the expected format.
- Prepared consistent data structures for frontend and backend communication.
- Established a foundation for future wheat disease prediction API integration.

### 4. Backend Integration Preparation

- Organized the backend application structure.
- Prepared the API layer for future prediction functionality.
- Planned integration between FastAPI and the React frontend.
- Kept the backend ready for integration with the trained machine learning model.

## Technologies Used

- Python
- FastAPI
- Pydantic
- Uvicorn
- REST API
- JSON

## Day 15 Outcome

- Successfully established the FastAPI backend application.
- Implemented the health check API.
- Prepared structured data validation using Pydantic.
- Established the foundation for future prediction API development and frontend integration.

## Next Steps

- Complete prediction API development.
- Integrate the trained wheat disease detection model.
- Connect the React frontend with FastAPI.
- Test API requests and responses using sample hyperspectral data.

**Note:** Prediction functionality and machine learning integration are future development steps; mock or sample outputs should not be presented as actual model predictions.


# TerraSpectra-AI – Day 15 Development Report

## Tasks and Development Activities

### 1. FastAPI Application Setup

- Created the FastAPI backend application.
- Configured the main application entry point.
- Prepared the backend environment and required dependencies.
- Verified that the application starts successfully.

### 2. Health Check API

- Implemented a `GET /health` endpoint.
- Added a status response to verify backend availability.
- Prepared the endpoint for monitoring application health.
- Verified backend availability through the health check API.

### 3. Pydantic Schema Development

- Created Pydantic models for structured data validation.
- Defined request and response data structures.
- Added validation rules to ensure that incoming API data follows the expected format.
- Prepared consistent data structures for frontend and backend communication.
- Established a foundation for future wheat disease prediction API integration.

### 4. Backend Integration Preparation

- Organized the backend application structure.
- Prepared the API layer for future prediction functionality.
- Planned integration between FastAPI and the React frontend.
- Kept the backend ready for integration with the trained machine learning model.

## Technologies Used

- Python
- FastAPI
- Pydantic
- Uvicorn
- REST API
- JSON

## Day 15 Outcome

- Successfully established the FastAPI backend application.
- Implemented the health check API.
- Prepared structured data validation using Pydantic.
- Established the foundation for future prediction API development and frontend integration.

## Next Steps

- Complete prediction API development.
- Integrate the trained wheat disease detection model.
- Connect the React frontend with FastAPI.
- Test API requests and responses using sample hyperspectral data.

**Note:** Prediction functionality and machine learning integration are future development steps; mock or sample outputs should not be presented as actual model predictions.


## Day 16 – FastAPI Backend Development

### TerraSpectra-AI Tasks and Development Activities

#### 1. FastAPI Application Setup

- Created the FastAPI backend application.
- Configured the main application entry point.
- Prepared the backend environment and required dependencies.
- Verified that the application starts successfully.

#### 2. Health Check API

- Implemented a `GET /health` endpoint.
- Added a status response to verify backend availability.
- Prepared the endpoint for monitoring application health.

#### 3. Pydantic Schema Development

- Defined request and response data models using Pydantic.
- Added input validation for structured API requests.
- Prepared schemas for future disease prediction functionality.
- Established consistent data formats for frontend and backend communication.

#### 4. Prediction API Development

- Prepared the `POST /predict` endpoint.
- Designed mock prediction responses for initial testing.
- Prepared the endpoint for future machine learning model integration.
- Included input validation and error-handling requirements.

#### 5. API Testing and Validation

- Prepared API testing using Swagger UI.
- Checked expected request and response formats.
- Planned validation for missing and invalid input data.

### Technologies Used

- Python
- FastAPI
- Pydantic
- Uvicorn
- REST API
- Swagger UI
- JSON

### Day 16 Development


<<<<<<< HEAD
# 🌱 TerraSpectra-AI

### Explainable Spectral Intelligence for Wheat Disease Detection

**Turning Hyperspectral Data into Explainable Agricultural Intelligence**

---

## 📌 Project Overview

TerraSpectra-AI is an AI-powered precision agriculture platform designed to detect fungal diseases and physiological stress in wheat crops using hyperspectral imaging and machine learning.

Unlike conventional RGB imaging techniques, which mainly capture visible colour changes, TerraSpectra-AI analyzes spectral information across Visible and Near-Infrared (VNIR) and Short-Wave Infrared (SWIR) wavelengths to identify subtle changes in crop reflectance.

The platform aims to support early disease detection, crop health monitoring, and explainable AI-based agricultural decision-making.

## 📅 Day 1 — Backend Development and FastAPI Setup

**Role:** Backend Developer

**Focus Area:** Backend Architecture and API Development

### 1. Objectives

The primary objective of Day 1 was to establish the backend foundation of TerraSpectra-AI using FastAPI. The work focused on preparing the application structure, defining API schemas, developing basic endpoints, and creating a foundation for future machine-learning model integration.

### 2. Tasks Planned

- **FastAPI Project Setup**
  - Initialize the backend project using Python and FastAPI.
  - Configure the application entry point.
  - Set up the required dependencies.
  - Configure Uvicorn for running the backend server.

- **API Structure and Schemas**
  - Design a modular backend architecture.
  - Organize API routes and application modules.
  - Create Pydantic schemas for request and response validation.
  - Define structured data formats for API communication.

- **Basic API Endpoints**
  - Develop initial REST API endpoints.
  - Configure HTTP request and response handling.
  - Prepare health-check and application-status endpoints.
  - Establish consistent JSON responses.

- **Future Model Prediction Endpoint**
  - Design an endpoint for future wheat disease predictions.
  - Prepare input schemas for spectral data.
  - Define the expected prediction response structure.
  - Plan integration between the backend API and trained machine-learning models.


  ## Day 18 – Project Documentation and Dashboard Overview

### Tasks and Development Activities

#### 1. Project Introduction

- Prepared the introduction for TerraSpectra-AI.
- Explained the purpose of smart agriculture and wheat disease detection.
- Described the role of hyperspectral imaging and artificial intelligence in crop health analysis.

#### 2. Hyperspectral Data Overview

- Explained the differences between RGB and hyperspectral imaging.
- Studied spectral information across multiple wavelengths.
- Reviewed SWIR sample data and wheat leaf spectral characteristics.
- Documented the importance of spectral reflectance in disease-related stress analysis.

#### 3. Dashboard Development Overview

- Documented the dashboard modules and their functionality.
- Reviewed dataset information and SWIR image visualization.
- Prepared the dashboard workflow for leaf coordinate visualization.
- Described spectral graphs and model result visualization.

#### 4. Frontend and Backend Integration

- Documented the communication between React and FastAPI.
- Reviewed the API-based data processing workflow.
- Prepared the dashboard for future machine learning model integration.

#### 5. AI Model Integration Planning

- Reviewed the planned wheat disease detection model integration.
- Prepared the dashboard structure for displaying prediction results.
- Identified future requirements for explainable AI visualizations.

### Technologies Used

- Python
- FastAPI
- React.js
- Pydantic
- NumPy
- Hyperspectral Imaging
- Artificial Intelligence
- REST API

### Day 18 Development Outcome

- Improved project documentation.
- Documented the hyperspectral data analysis workflow.
- Prepared the dashboard module overview.
- Clarified frontend and backend responsibilities.
- Established the roadmap for future AI model integration.

### Next Steps

- Improve spectral data visualizations.
- Complete frontend and backend integration.
- Integrate the trained machine learning model.
- Test prediction results using sample hyperspectral data.
- Improve dashboard usability and error handling.

### Current Project Status

The project currently focuses on controlled wheat-leaf hyperspectral samples. Model integration and prediction validation are ongoing development activities.


Improved project documentation.
- Documented the hyperspectral data analysis workflow.
- Prepared the dashboard module overview.
- Clarified frontend and backend responsibilities.
- Established the roadmap for future AI model integration.

### Next Steps

- Improve spectral data visualizations.
- Complete frontend and backend integration.
- Integrate the trained machine learning model.
- Test prediction results using sample hyperspectral data.
- Improve dashboard usability and error handling.

### Current Project Status

The project currently focuses on controlled wheat-leaf hyperspectral samples. Model integration and prediction validation are ongoing development activities.