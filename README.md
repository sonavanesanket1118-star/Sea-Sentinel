# Sea-Sentinel 
# 🌊 SonarGuard AI
  ### AI-Powered Marine Debris & Acoustic Anomaly Detection Platform

## 📌 1. Project Overview

**SonarGuard AI** is an AI-powered underwater monitoring and acoustic intelligence platform designed to detect, classify, localize, and assess submerged marine debris and unusual underwater acoustic signatures using Side-Scan Sonar (SSS) imagery.

The platform combines computer vision, deep learning, anomaly detection, underwater geometric analysis, and GIS visualization to support marine environmental monitoring and underwater infrastructure inspection.

It aims to identify objects such as:

- Ghost fishing nets
- Submerged industrial tires
- Shipping containers
- Underwater cables and pipelines
- Unidentified seabed objects
- Unusual acoustic signatures

The project is developed as a prototype concept for **Smart India Hackathon 2026**, supporting marine sustainability and UN Sustainable Development Goal 14.

---

## 🎯 2. Problem Statement

Marine debris and submerged artificial objects create significant challenges for ocean ecosystems, maritime navigation, and underwater infrastructure.

Traditional underwater inspection methods often require extensive manual analysis of sonar imagery and specialized survey operations.

Key challenges include:

- Difficulty identifying submerged debris in large sonar datasets.
- Time-consuming manual sonar interpretation.
- Limited automated detection of previously uncataloged objects.
- Lack of integrated risk assessment and geospatial visualization.
- Difficulty maintaining structured inspection and verification records.

### Our Solution

SonarGuard AI introduces an integrated intelligence pipeline that automates sonar-image analysis, highlights suspicious underwater objects, estimates their physical characteristics, and provides an operator-assisted verification workflow.

---

## 🚀 3. Key Features

### 3.1 AI-Based Object Detection

- YOLOv8-based object localization architecture.
- Bounding-box detection of underwater objects.
- Classification of potential marine debris.
- Confidence-based detection prioritization.

### 3.2 Acoustic Anomaly Detection

- Variational Autoencoder (VAE) architecture.
- Latent-space representation of sonar signatures.
- Reconstruction-error-based anomaly identification.
- Identification of potentially unfamiliar acoustic patterns.

### 3.3 Underwater Shadow Geometry

- Analysis of sonar shadow morphology.
- Approximate object-height estimation.
- Geometric calculations using sonar altitude and range measurements.
- Measurement uncertainty considerations.

### 3.4 Explainable Risk Assessment

An additive risk-scoring framework evaluates detected objects using:

| Risk Parameter                 | Maximum Points |
| ------------------------------ | -------------: |
| Target Classification          |             35 |
| Detection Confidence           |             20 |
| Depth & Ecological Sensitivity |             15 |
| Estimated Object Height        |             15 |
| Navigation Proximity           |             15 |
| Acoustic Anomaly Adjustment    |             10 |

**Note:** The anomaly adjustment must be incorporated into a documented normalization or capped scoring rule because the listed maximums total 110 points.

### 3.5 GIS Command Center

- Interactive underwater inspection map.
- Geographic visualization of detected objects.
- Survey-area representation.
- Location-based inspection records.
- Support for Indian coastal survey locations.

### 3.6 Human-in-the-Loop Verification

Operators can review AI-generated detections and assign one of three states:

- CONFIRM — Detection verified.
- REJECT — False positive.
- ESCALATE — Requires additional inspection or ROV ground-truthing.

### 3.7 Automated Inspection Reports

- PDF report generation.
- Unique incident identifiers.
- Detection information and telemetry.
- Risk assessment breakdown.
- Acoustic anomaly observations.
- Scientific limitations and verification status.

---

## 🧠 4. System Architecture

The proposed system follows a nine-stage processing pipeline:

```mermaid
flowchart TD
    A[Sonar Data Ingestion]
    B[Image Preprocessing]
    C[YOLOv8 Object Detection]
    D[VAE Anomaly Detection]
    E[3D Shadow Geometry]
    F[Explainable Risk Engine]
    G[GIS Localization]
    H[Human Verification]
    I[PDF Report Generation]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

### Processing Workflow

1. Upload Side-Scan Sonar imagery.
2. Apply image enhancement and despeckling.
3. Detect potential underwater objects.
4. Evaluate unusual acoustic signatures.
5. Estimate object height using sonar shadow geometry.
6. Calculate an explainable risk score.
7. Display detections on the GIS interface.
8. Allow operator verification.
9. Generate an inspection report.

---

## 🛠️ 5. Technology Stack

| Component            | Technology              |
| -------------------- | ----------------------- |
| Frontend             | Next.js 14              |
| Programming Language | TypeScript              |
| Styling              | Tailwind CSS            |
| AI Detection         | YOLOv8                  |
| Anomaly Detection    | Variational Autoencoder |
| Deep Learning        | PyTorch                 |
| Model Deployment     | ONNX Runtime            |
| Mapping              | Leaflet / React-Leaflet |
| Visualization        | Recharts                |
| Reporting            | jsPDF                   |
| Runtime              | Node.js                 |

---

## 📂 6. Project Structure

```text
SonarGuard-AI/
│
├── public/
│   ├── images/
│   ├── sonar-samples/
│   └── icons/
│
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── dashboard/
│   │   ├── detection/
│   │   ├── analytics/
│   │   └── reports/
│   │
│   ├── components/
│   │   ├── dashboard/
│   │   ├── sonar/
│   │   ├── maps/
│   │   └── reports/
│   │
│   ├── lib/
│   │   ├── risk-engine.ts
│   │   ├── shadow-geometry.ts
│   │   └── anomaly-scoring.ts
│   │
│   └── types/
│
├── models/
│   ├── yolov8/
│   └── vae/
│
├── scripts/
│   └── run_tests.js
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── MODEL.md
│   ├── DATASET.md
│   ├── API.md
│   ├── LIMITATIONS.md
│   └── DEPLOYMENT.md
│
├── package.json
├── README.md
├── LICENSE
└── .gitignore
```

---

## ⚙️ 7. Installation and Setup

### Prerequisites

- Node.js 18 or higher
- npm 9 or higher
- Git
- Modern web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/SonarGuard-AI.git
```

### Step 2: Navigate to Project Directory

```bash
cd SonarGuard-AI
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Run Tests

```bash
node scripts/run_tests.js
```

### Step 5: Start Development Server

```bash
npm run dev
```

### Step 6: Open in Browser

```text
http://localhost:3000
```

---

## 📊 8. AI and Mathematical Models

### YOLOv8 Object Detection

The proposed detection model identifies underwater objects from sonar waterfall imagery using bounding-box localization.

### Variational Autoencoder

The VAE learns representations of normal sonar signatures.

Anomaly detection is based on reconstruction error:

[
E(x)=|x-\hat{x}|^2
]

A higher reconstruction error indicates a potentially unusual acoustic signature.

### Shadow-Based Height Estimation

The proposed geometric approximation is:

[
H=\frac{L_s \times H\_{alt}}{R_s+L_s}
]

Where:

- H = Estimated object height.
- Ls = Sonar shadow length.
- Halt = Sonar altitude above seabed.
- Rs = Slant range to the target.

The calculation assumes suitable sonar geometry and requires calibration against actual survey measurements.

---

## 🗺️ 9. Potential Application Areas

- Marine debris monitoring.
- Underwater environmental surveys.
- Port and harbor inspection.
- Submerged infrastructure monitoring.
- Seabed mapping and observation.
- Marine conservation research.
- Research-oriented acoustic anomaly detection.

---

## 🔐 10. Security and Data Integrity

SonarGuard AI should incorporate:

- Secure file-upload validation.
- Authentication and role-based access control.
- Input sanitization.
- Audit logging for operator decisions.
- Protection of sensitive survey coordinates.
- Secure API communication.
- Model and dataset integrity verification.

---

## 🧪 11. Testing and Performance

The project includes a proposed automated testing framework for:

- Mathematical geometry validation.
- Risk-scoring calculations.
- Anomaly-scoring behavior.
- Input validation.
- Processing pipeline functionality.

Performance figures should be published only after reproducible benchmarking on documented hardware and representative sonar datasets.

---

## ⚠️ 12. Scientific Limitations

SonarGuard AI is a research and demonstration prototype.

Important limitations:

- AI predictions require human verification.
- Detection accuracy depends on training-data quality.
- Sonar imagery can contain noise and ambiguous reflections.
- Height calculations are simplified geometric approximations.
- Acoustic anomalies do not independently establish object identity.
- Mine-like acoustic morphology must never be interpreted as confirmation of an explosive device.

The platform is not a certified naval navigation, mine-detection, or explosive ordnance disposal system.

---

## 🌍 13. Sustainable Development Goals

**UN SDG 14 — Life Below Water**

SonarGuard AI supports the broader goals of:

- Reducing marine pollution.
- Improving underwater environmental monitoring.
- Supporting marine ecosystem conservation.
- Encouraging responsible ocean-resource management.

Official reference: [https://sdgs.un.org/goals/goal14](https://sdgs.un.org/goals/goal14)

---

## 🔮 14. Future Enhancements

- Integration with real-world Side-Scan Sonar datasets.
- Improved multi-class underwater object detection.
- Real-time sonar stream processing.
- Edge AI deployment on NVIDIA Jetson.
- ROV-assisted inspection integration.
- Advanced bathymetric visualization.
- Multi-sensor data fusion.
- Improved model explainability and uncertainty estimation.

---

## 👥 15. Project Information

**Project Name:** SonarGuard AI

**Domain:** Artificial Intelligence / Marine Technology / Environmental Monitoring

**Hackathon:** Smart India Hackathon 2026

**Focus Area:** Marine Debris Detection and Underwater Acoustic Intelligence

**SDG Alignment:** UN Sustainable Development Goal 14

**Project Status:** Prototype / Research and Development

**Developed By:** Sonavane Sanket

**Institution:** ADCET, Ashta

**Team Leader:** Sonavane Sanket

---

## 📜 16. License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

## ⭐ 17. Support the Project

If you find this project interesting:

- Star ⭐ the repository.
- Fork the repository.
- Report bugs through GitHub Issues.
- Contribute improvements through Pull Requests.


