# 🔍 PIXENTRA – Explainable AI Image Forensics

> Detect, localize, and explain digital image manipulation. PIXENTRA is a full-stack AI-powered image forensics platform combining deep learning, pixel-level forgery localization, multi-evidence forensic analysis, and calibrated probability estimation.

![Next.js](https://img.shields.io/badge/Next.js-16-black)
![React](https://img.shields.io/badge/React-19-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6)
![Python](https://img.shields.io/badge/Python-3776AB)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C)
![FastAPI](https://img.shields.io/badge/FastAPI-009688)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248)
![AWS](https://img.shields.io/badge/AWS-S3-FF9900)
![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4)
![Razorpay](https://img.shields.io/badge/Razorpay-Payments-3395FF)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-black)

---

## 🌐 Links

**Live Demo:** https://pixentra-ai.vercel.app/

**GitHub Repository:** https://github.com/pulkitsinha17/explainable-image-forensics

---

## 📖 About

PIXENTRA is a modern full-stack AI/ML application designed to identify, localize, and explain digital image manipulation through an intelligent multi-evidence forensic analysis pipeline.

Unlike conventional image forgery detection systems that simply classify an image as authentic or manipulated, PIXENTRA identifies suspicious regions at the pixel level and analyzes multiple complementary forensic signals to explain the evidence behind its predictions.

The platform combines Multi-View Pixel-wise Contrastive Learning (MPC), a custom multi-evidence neural network, calibrated image-level classification, and cloud-based application infrastructure to deliver an interactive and explainable digital image forensics experience.

Users can upload images, investigate potentially manipulated regions, examine forensic evidence, track previous analyses, and generate comprehensive downloadable forensic reports.

---

## ✨ Features

### 🤖 AI & Image Forensics

- AI-powered image forgery detection
- Pixel-level image manipulation localization
- MPC-based deep learning localization
- Multi-evidence forensic feature extraction and fusion
- Calibrated image-level manipulation probabilities
- Confidence-aware classification with inconclusive outcomes
- Combined forensic manipulation and authenticity scores
- Prediction certainty assessment
- Estimated percentage of manipulated image area
- Interactive localization heatmaps and binary manipulation masks
- Compression, frequency, noise, local statistics, ELA, and metadata analysis
- Automated explainable forensic assessments

### 🖥️ Web Application

- 🔐 Secure authentication and user management using Clerk
- 📤 Drag-and-drop image upload
- ☁️ Private cloud image storage using AWS S3
- 📊 Personalized dashboard with forensic analytics
- 🔄 Interactive split-slider and side-by-side image comparison
- 📈 Detailed forensic evidence breakdown
- 🗂️ Personal analysis history
- 📄 Automated PDF forensic report generation
- 📥 Report preview, download, and sharing
- 💬 Analysis feedback and user ratings
- ⚙️ Account and application settings
- 💳 Razorpay subscription integration
- 🔔 Secure payment webhook handling
- 📊 Plan-based analysis limits and usage tracking
- 🌙 Light and dark mode
- 📱 Responsive modern user interface
- 🚀 Cloud-based frontend deployment

---

## 🛠 Tech Stack

### Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS

### Backend

- Next.js API Routes
- Python
- FastAPI
- REST APIs
- Uvicorn

### Artificial Intelligence & Machine Learning

- PyTorch
- Deep Learning
- Computer Vision
- Multi-View Pixel-wise Contrastive Learning (MPC)
- StrongMultiEvidenceNet
- Multi-Evidence Feature Fusion
- Neural Network-Based Classification
- Semantic Image Segmentation
- Logistic Probability Calibration

### Database

- MongoDB Atlas
- Mongoose ODM

### Authentication

- Clerk Authentication
- User and Session Management
- Protected Application Routes

### Cloud Storage

- Amazon Web Services (AWS)
- Amazon S3
- Private Object Storage

### Payments

- Razorpay
- Recurring Subscriptions
- Payment Verification
- Webhook Signature Verification
- Plan-Based Usage Management

### Model Development

- Kaggle Notebooks
- NVIDIA Tesla T4 GPU
- CUDA
- PyTorch

### Deployment & Version Control

- Vercel
- Independently Hosted FastAPI Inference Service
- Git
- GitHub

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["User - Next.js Web Application"] --> B["Clerk Authentication"]
    B --> C["Next.js API Routes"]

    C --> D["MongoDB Atlas"]
    C --> E["AWS S3 Storage"]
    C --> F["FastAPI ML Backend"]
    C --> R["Razorpay Subscriptions"]

    R --> S["Webhook Verification"]
    S --> D

    F --> G["Image Preprocessing"]
    G --> H["MPC Localization Backbone"]
    G --> I["Multi-Evidence Forensic Analysis"]

    H --> J["StrongMultiEvidenceNet"]
    I --> J

    J --> K["Pixel-Level Localization"]
    J --> L["270-Dimensional Feature Extraction"]

    L --> M["Image-Level Neural Classifier"]
    M --> N["Logistic Probability Calibration"]
    N --> O["Confidence Assessment"]

    K --> P["Combined Forensic Assessment"]
    O --> P

    P --> Q["Heatmaps, Evidence and Explanations"]
    Q --> T["Analysis Dashboard and PDF Reports"]
```

The application follows a modular architecture that separates the user interface, application APIs, authentication, database management, cloud storage, payments, and machine learning inference.

---

## ⚙️ How It Works

1. The user signs in securely using Clerk authentication.
2. A supported image is uploaded through the web application.
3. The image is stored using AWS S3 cloud storage.
4. The Next.js application communicates with the FastAPI machine learning backend.
5. The image is converted to RGB and resized to 512 × 512 pixels for model inference.
6. The MPC-based localization backbone extracts manipulation-sensitive visual features.
7. Multiple forensic evidence channels analyze complementary image inconsistencies.
8. StrongMultiEvidenceNet combines visual and forensic representations.
9. The localization network generates pixel-level manipulation probability maps.
10. A lightweight neural classifier processes a 270-dimensional feature vector.
11. Logistic calibration produces an image-level manipulation probability.
12. Confidence assessment and localization evidence contribute to the combined forensic verdict.
13. The original image, localization heatmap, forensic scores, and explanations are displayed.
14. Analysis records are managed using MongoDB, while image artifacts are stored in AWS S3.
15. The user can revisit the analysis, provide feedback, view History or generate a downloadable PDF forensic report.

---

## 🔬 Multi-Evidence Forensic Engine

PIXENTRA combines deep learning-based localization with complementary digital forensic techniques instead of relying on a single detection method.

| Evidence Channel | Description |
|---|---|
| MPC Localization | Identifies suspicious image regions using learned manipulation-sensitive features. |
| Compression Analysis | Detects inconsistencies introduced by image compression and recompression. |
| Frequency / Noise Analysis | Examines abnormal frequency patterns and noise-related inconsistencies. |
| Local Statistical Analysis | Detects irregularities in local image textures and pixel statistics. |
| Error Level Analysis (ELA) | Highlights differences in compression error across image regions. |
| Metadata Analysis | Examines available EXIF and image metadata for consistency indicators. |

The complementary forensic representations are integrated through a multi-evidence fusion network to provide a more informative and explainable assessment.

---

## 🧠 AI/ML Architecture

PIXENTRA uses an MPC-based multi-evidence localization network combined with a lightweight image-level neural classifier.

### Localization Network

- MPC-based manipulation-sensitive feature extraction
- StrongMultiEvidenceNet architecture
- RGB and complementary forensic feature processing
- Multi-branch spatial evidence fusion
- Metadata-conditioned feature processing
- Pixel-wise manipulation probability maps
- Binary manipulation mask generation
- Heatmap and localization overlay visualization

### Image-Level Classification

The image-level classifier uses a 270-dimensional feature vector derived from:

- Global average-pooled features
- Global maximum-pooled features
- Pixel-level localization statistics
- Manipulation probability percentiles
- Estimated suspicious region area
- Localization certainty
- Forensic evidence contributions

The localization backbone remains frozen during image-level classifier training, preserving its learned localization representations.

| Model Component | Configuration |
|---|---:|
| Localization Backbone Parameters | 76,642,119 |
| Trainable Classifier Parameters | 56,641 |
| Image-Level Feature Dimensions | 270 |
| Model Input Resolution | 512 × 512 |
| Optimizer | AdamW |

---

## 📊 Calibrated Probability & Confidence Assessment

Raw neural network predictions are not necessarily reliable estimates of real-world probability.

PIXENTRA incorporates a separate logistic probability calibration stage to convert image-level classifier outputs into more interpretable manipulation probabilities.

The calibration model is fitted using an independent calibration dataset, while a separate validation dataset is used for threshold selection.

Prediction confidence is calculated as:

$$C = 2|P - 0.5|$$

Where:

- **P** is the calibrated image-level manipulation probability.
- **C** represents confidence derived from the calibrated probability.

### Decision Outcomes

| Outcome | Description |
|---|---|
| 🟢 Authentic | The combined assessment indicates limited evidence of manipulation. |
| 🔴 Manipulated | The combined assessment identifies evidence consistent with digital manipulation. |
| 🟡 Inconclusive | The available evidence or prediction confidence is insufficient for a confident binary decision. |

---

## 🎯 Pixel-Level Forgery Localization

Unlike traditional image classification systems that only predict whether an image is manipulated, PIXENTRA also identifies where suspicious manipulation may have occurred.

The localization pipeline generates:

- Pixel-wise manipulation probability maps
- Binary forgery masks
- Color-coded localization heatmaps
- Original image overlays
- Estimated manipulated area
- Interactive original-versus-localization comparison

This enables users to investigate suspicious image regions rather than relying only on a final classification label.

---

## 📁 Supported Image Formats

- ✅ JPG
- ✅ JPEG
- ✅ PNG
- ✅ WEBP

**Maximum upload size:** 10 MB

---

## 📷 Screenshots

### 🏠 Landing Page

A modern landing page introducing PIXENTRA's explainable forensic capabilities, with an interactive image comparison and overview of the platform.

![Landing Page](public/screenshots/landing.webp.png)

---

### 📊 Dashboard

A personalized dashboard featuring total analyses, monthly usage, manipulation detection statistics, average forensic scores, and analysis activity.

![Dashboard](public/screenshots/dashboard.webp.png)

---

### 🔍 AI Analysis Results

Interactive forensic analysis featuring pixel-level localization, manipulation scores, prediction certainty, authenticity scores, suspicious region area, multi-evidence breakdown, and explainable forensic assessments.

![Analysis Results](public/screenshots/analysis.webp.png)

---

### 📄 Forensic Report

Automatically generated forensic PDF reports containing analysis summaries, original images, localization heatmaps, evidence breakdowns, image metadata, and scientific interpretation notes.

![Forensic Report](public/screenshots/report.webp.png)

---

## 📚 Datasets

PIXENTRA was developed and evaluated using established image manipulation and digital forensic datasets.

| Dataset | Purpose |
|---|---|
| CASIA2 | Image forgery detection and model development |
| Columbia | Image splicing detection and pixel-level localization |
| IMD2020 | Real-world image manipulation analysis |
| COVERAGE | Unseen external evaluation and copy-move forgery analysis |

### Image-Level Dataset Distribution

The calibrated image-level classification pipeline was developed using a pool of **19,232 images** from CASIA2, Columbia, and IMD2020.

| Dataset Split | Images | Distribution |
|---|---:|---:|
| Training | 13,453 | ~70% |
| Calibration | 1,926 | ~10% |
| Validation | 1,926 | ~10% |
| Held-Out Testing | 1,927 | ~10% |
| **Total** | **19,232** | **100%** |

COVERAGE was excluded from this development pool and reserved for external evaluation.

---

## 📈 Model Performance

### Image-Level Forgery Detection

The calibrated image-level classifier was evaluated on an independent held-out test set of **1,927 images**.

| Evaluation Metric | Performance |
|---|---:|
| Accuracy | **97.30%** |
| F1-Score | **97.60%** |
| ROC-AUC | **0.9975** |
| PR-AUC | **0.9981** |
| Brier Score | **0.0205** |
| Fine-Tuned Validation ROC-AUC | **0.9960** |

### Confusion Matrix

| Actual / Predicted | Authentic | Manipulated |
|---|---:|---:|
| Authentic | **819** | 13 |
| Manipulated | 39 | **1,056** |

The binary classifier correctly classified 1,875 out of 1,927 held-out test images.

### Pixel-Level Localization Performance

| Model | Precision | Recall | F1-Score | IoU |
|---|---:|---:|---:|---:|
| MPC | 73.49% | 81.68% | 73.48% | 67.22% |
| MPC + RGB | 78.40% | 80.06% | 76.23% | 70.79% |
| **PIXENTRA Multi-Evidence** | **80.78%** | **82.95%** | **79.77%** | **74.13%** |

The multi-evidence model improves the reported localization metrics compared with the evaluated MPC and MPC + RGB baselines.

### Additional Dataset Evaluation

| Dataset | Evaluation Metric | Performance |
|---|---|---:|
| IMD2020 | Image-Level ROC-AUC | 94.87% |
| IMD2020 | Image-Level F1-Score | 81.91% |
| Columbia | Pixel-Level F1-Score | 89.53% |
| Columbia | Pixel-Level IoU | 86.43% |

These results represent specific experimental evaluation protocols and should not be interpreted as guaranteed performance on arbitrary real-world images.

---

## ☁️ Database & Cloud Storage

### MongoDB Atlas

MongoDB Atlas, integrated through Mongoose, manages application-level information such as:

- User records
- Image analysis records
- Forensic analysis results
- Analysis history
- Usage tracking and subscription information

### AWS S3

Amazon S3 provides private object storage for forensic image artifacts, including:

- Original uploaded images
- Generated localization heatmaps
- Binary manipulation masks
- Forensic image overlays

This separates application data from image storage and supports a modular cloud-based architecture.

---

## 🔐 Authentication & Security

PIXENTRA integrates Clerk authentication for user identity, session management, and protected application access.

The application incorporates:

- User authentication and session management
- Protected dashboard and analysis routes
- User-specific analysis history
- Private AWS S3 object storage
- Environment-based secret management
- Backend service authentication
- Razorpay webhook signature verification
- Server-side subscription and usage management

---

## 💳 Subscription & Payment Integration

PIXENTRA includes subscription infrastructure using Razorpay to support plan-based access to forensic analysis.

| Plan | Analysis Limit |
|---|---|
| Free | 5 lifetime analyses |
| Monthly | 25 analyses per billing month |
| Yearly | 300 analyses per year |

The billing architecture includes Razorpay checkout, recurring subscriptions, webhook verification, subscription lifecycle handling, and analysis usage tracking.

Payment integration is currently configured in Razorpay Test Mode.

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/pulkitsinha17/explainable-image-forensics.git
cd explainable-image-forensics
```

### Install Frontend Dependencies

```bash
npm install
```

### Run the Frontend Development Server

```bash
npm run dev
```

Open the application locally at:

```text
http://localhost:3000
```

### Machine Learning Backend

### Start the Machine Learning Backend

Navigate to the ML backend directory:

```bash
cd ml_backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment (Windows):

```powershell
.venv\Scripts\activate
```

Install the required Python dependencies and ensure the model checkpoints are available in the `ml_backend/models/` directory.

Required model files:

- `pixentra_forensic_classifier_bundle.pth`
- `best_multi_evidence_stage1.pth`
- `MPC_CASIAv2_stage2_weights.pth`

Start the FastAPI inference server:

```bash
python run.py
```

The ML backend will be available at:

- Backend API: http://localhost:8001

Ensure both the Next.js frontend and FastAPI backend are running simultaneously for complete forensic analysis functionality.

---

## 🔑 Environment Variables

Create a `.env.local` file in the project root and configure the required application credentials.

Refer to the repository's `.env.example` file for the complete configuration.

### Application

```env
NEXT_PUBLIC_APP_URL=
```

### Authentication – Clerk

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

### Database – MongoDB Atlas

```env
MONGODB_URI=
```

### Cloud Storage – AWS S3

```env
AWS_REGION=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET_NAME=
```

### Machine Learning Backend

```env
ML_BACKEND_URL=
ML_BACKEND_SECRET=
```

### Payments – Razorpay

```env
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_MONTHLY_PLAN_ID=
RAZORPAY_YEARLY_PLAN_ID=
RAZORPAY_WEBHOOK_SECRET=
```

Configure the FastAPI service separately with its required model paths, internal authentication secret, and CORS settings.

Never commit actual API keys, database credentials, AWS credentials, webhook secrets, or private environment files to GitHub.

---

## 📂 Project Structure

```text
explainable-image-forensics/
│
├── app/                  # Next.js pages and application API routes
├── components/           # Reusable UI components
├── lib/                  # Application utilities and service integrations
├── ml_backend/           # FastAPI machine learning inference service
├── models/               # Application models
├── public/               # Static assets
│   ├── images/           # Application images
│   └── screenshots/      # README screenshots
│       ├── landing.webp
│       ├── dashboard.webp
│       ├── analysis.webp
│       └── report.webp
│
├── .env.example          # Environment configuration template
├── .gitignore
└── README.md
```

---

## 🎯 Key Highlights

- End-to-End Full-Stack AI/ML Architecture
- Explainable Artificial Intelligence (XAI)
- Deep Learning and Computer Vision
- MPC-Based Pixel-Level Forgery Localization
- Multi-Branch Forensic Evidence Fusion
- Frozen Deep Learning Backbone
- Lightweight Image-Level Neural Classification
- Independent Logistic Probability Calibration
- Confidence-Aware Decision-Making
- Cross-Dataset Model Evaluation
- REST API-Based Machine Learning Integration
- Clerk Authentication
- MongoDB Atlas and Mongoose Integration
- AWS S3 Cloud Storage
- Automated PDF Forensic Report Generation
- Interactive Data Visualization
- Razorpay Subscription and Webhook Architecture
- Modular Cloud Deployment

---

## 🌍 Use Cases

- Digital image authenticity assessment
- Digital forensic investigations
- Journalism and media verification
- Social media content verification
- Cybersecurity and digital evidence analysis
- Document image manipulation detection
- Misinformation investigation
- Academic and forensic research

---

## 🔮 Future Enhancements

- Batch image forensic analysis
- Video and deepfake detection
- Enhanced generative AI image manipulation detection
- Improved cross-dataset generalization
- Faster inference through model optimization
- Expanded forensic evidence channels
- Advanced uncertainty estimation
- Enhanced forensic reporting and visualization

---

**GitHub:** https://github.com/pulkitsinha17

---

## ⚠️ Disclaimer

PIXENTRA is an AI-assisted digital image forensics platform designed to support image authenticity assessment.

Its predictions are probabilistic and may be affected by image compression, resizing, post-processing, dataset differences, and previously unseen manipulation techniques.

The generated forensic assessments should be used as investigative support and should not be considered definitive legal or scientific proof of image authenticity or manipulation.

---

## ⭐ If you found this project useful

Give it a ⭐ on GitHub!

---

<div align="center">

<img src="public/pixentra-logo.svg" alt="PIXENTRA Logo" width="200"/>

**Detect. Localize. Explain.**

*Uncover the Truth Behind Every Image.*

[Explore PIXENTRA](https://pixentra-ai.vercel.app/)

</div>
