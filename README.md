# 🏥 Med-Gem: AI-Powered Clinical Decision Support System

**A general-purpose clinical AI agent that democratizes expert diagnostics across radiology, dermatology, and general medicine, while bridging the communication gap between doctors and patients.**

## Project Description

**Med-Gem** is a lightweight, multimodal AI application built on Google's **MedGemma 1.5-4b-it** model. While highly effective at addressing radiologist scarcity, its architecture is designed as a **universal clinical assistant** adaptable to any medical imaging modality (X-ray, MRI, Dermatology, Ophthalmology) and text-based consultation. It automates the entire care loop—from broad diagnostics to specialized triage and patient education.

### Key Features Prominently Implemented:

*   **🔍 Universal Medical Image Analysis:**
    The system is not limited to radiology. Through its **"General Medical Image Analysis"** mode, it can interpret diverse clinical imagery including dermatological lesions, ophthalmologic fundus scans, and pathology slides, providing key findings and diagnostic impressions for a wide range of specialties.

*   **🦴 Specialized High-Sensitivity Triage:**
    For critical trauma cases, the system features a dedicated **"High-Sensitivity Mode"** that switches the model's reasoning strategy to a chain-of-verification process. This explicitly scrutinizes cortical margins for subtle fractures, acting as a relentless "second pair of eyes" for emergency settings.

*   **🗣️ Patient Communication Bridge:**
    Recognizing that medical reports are often unintelligible to patients, Med-Gem includes a **Patient-Friendly Explanation** engine. It automatically translates technical findings (e.g., "Erythema," "Non-displaced fracture") into plain, comforting language (e.g., "Redness," "Clean broken bone"), fostering health literacy.

*   **💊 Automated Treatment Planning:**
    Beyond diagnosis, the system generates evidence-based management protocols. It suggests immediate stabilization steps, pharmacologic references, and follow-up care guidelines, acting as a force multiplier for general practitioners in remote or resource-constrained clinics.

*   **🖥️ Interactive Clinical Dashboard:**
    A fully functional **Gradio** web interface allows clinicians to upload any medical scan, toggle between general and high-sensitivity modes, and receive real-time, structured reports with visual progress indicators.

*   **🌍 Impact Quantification:**
    The project includes a data-driven assessment module that visualizes the potential impact of AI triage on reducing diagnostic wait times, applicable across global healthcare deserts.
