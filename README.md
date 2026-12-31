
<div align="center">

  
## Application Preview

### HDD Anomaly Detection

![HDD Anomaly Assessment](screenshots/hdd-assessment.png)

Model-specific AI anomaly detection combined with independent SMART diagnostics.

### SSD Diagnostics

![SSD Assessment](screenshots/ssd-assessment.png)

SMART-based SSD diagnostics, including temperature, media errors and reported endurance usage.

<details>
<summary><b>Storage Dashboard and Drive Selection</b></summary>

### Storage Dashboard

![Storage Dashboard](screenshots/dashboard.webp)

### Connected Drive Selection

![Drive Selection](screenshots/drive-selection.png)

*Serial number endings have been concealed for privacy.*

</details>

<details>
<summary><b>Detailed SMART Diagnostics</b></summary>

### Drive Identity and SMART Findings

![Diagnostic Details](screenshots/diagnostic-details1.png)

### SMART Attributes and Recommended Actions

![SMART Readings](screenshots/diagnostic-details2.png)

</details>

<details>
<summary><b>AI Model Performance and Evaluation</b></summary>

### Independent Test Results

![Model Performance](screenshots/model-performance1.png)

### Manufacturer-Level Evaluation

![Manufacturer Evaluation](screenshots/model-performance2.png)

Anomaly flag rates are not failure prediction accuracy or manufacturer reliability rankings.

</details>

---


# DriveGuard AI

### Intelligent HDD Diagnostics and Anomaly Detection

![Version](https://img.shields.io/badge/Version-1.0.0--beta.1-14b8a6?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Public_Beta-orange?style=for-the-badge)

Understand your storage devices before problems become critical.

[![Download DriveGuard AI](https://img.shields.io/badge/Download-DriveGuard_AI-14b8a6?style=for-the-badge&logo=github)](https://github.com/sasmithapasindu/DriveGuard-AI/releases/download/v1.0.0-beta.1/DriveGuard_AI_Desktop_v1.0.0-beta.1.zip)

[View Releases](https://github.com/sasmithapasindu/DriveGuard-AI/releases) · [Report a Bug](https://github.com/sasmithapasindu/DriveGuard-AI/issues)

</div>

---

## About DriveGuard AI

DriveGuard AI is an intelligent storage diagnostic application designed to help users identify unusual HDD behavior and understand the condition of their storage devices.

It combines machine learning, SMART diagnostics and model-specific anomaly detection with a modern liquid glass interface.

Unlike a conventional SMART monitoring utility, DriveGuard AI also evaluates unusual patterns across multiple HDD attributes using trained Isolation Forest models.

## Key Features

- **Direct Drive Scanning** — Detect and assess connected storage devices.
- **AI Anomaly Detection** — Dedicated models for 233 exact HDD models.
- **SMART Diagnostics** — Analyze reported sector errors, CRC errors, temperature and other indicators.
- **SSD Diagnostics** — SMART-based assessment of SATA and NVMe SSDs.
- **Drive Identity Verification** — Compare physical labels against electronically reported model identities.
- **Liquid Glass Interface** — Modern, responsive and user-friendly dashboard.
- **Report Export** — Export diagnostic assessments as CSV files.
- **Local Processing** — Assess drives on your own computer using read-only SMART queries.

## AI Model Overview

| Metric | Result |
|---|---:|
| Supported exact HDD models | 233 |
| Manufacturer groups | 9 |
| Unique HDD samples | 37,765 |
| Training drives | 26,371 |
| Validation drives | 5,665 |
| Independent test drives | 5,729 |
| Total decision trees | 69,900 |
| Anomaly-flagged test drives | 371 |
| Test anomaly flag rate | 6.48% |

The anomaly flag rate represents the proportion of test drives identified as unusual. It does not represent prediction accuracy or a failure probability.

## Supported HDD Manufacturers

| Manufacturer | Supported models |
|---|---:|
| Western Digital | 81 |
| Seagate | 81 |
| Toshiba | 21 |
| Hitachi | 20 |
| Samsung | 18 |
| HGST | 7 |
| Apple | 3 |
| Maxtor | 1 |
| Fujitsu | 1 |
| **Total** | **233** |

## Storage Device Support

| Feature | HDD | SATA SSD | NVMe SSD |
|---|---|---|---|
| Direct scanning | Yes | Yes | Yes |
| SMART diagnostics | Yes | Yes | Yes |
| AI anomaly detection | Supported models | Not yet | Not yet |
| Diagnostic report export | Yes | Yes | Yes |

Actual SMART accessibility depends on the drive, controller and system permissions.

## Installation

### Requirements

- Windows PC
- Python 3.12 (64-bit)
- smartmontools
- Internet connection for initial dependency installation


### Getting Started

1. Install [Python 3.12 (64-bit)](https://www.python.org/downloads/).
2. Install [smartmontools](https://www.smartmontools.org/).
3. Download the desktop ZIP from the [release page](https://github.com/sasmithapasindu/DriveGuard-AI/releases/tag/v1.0.0-beta.1).
4. Extract the entire ZIP into a folder.
5. Right-click `Start_DriveGuard.bat` and select **Run as administrator**.
6. Wait for the application to open automatically.
7. Select **Scan drive**, choose a connected device and read its SMART data.

### Troubleshooting

- Do not run the application directly from inside the ZIP archive.
- If the browser does not open automatically, visit http://127.0.0.1:8501 manually.
- Keep the command prompt window open while using the application.
- Administrator privileges may be required to access SMART data.
- Only run the launcher with elevated privileges if you trust the downloaded package.
- Press Ctrl+C in the command prompt to stop the application.

## Technologies Used

- Python
- Streamlit
- Scikit-learn
- Isolation Forest
- LightGBM
- Pandas
- NumPy
- smartmontools
- HTML and CSS

## Privacy and Safety

DriveGuard AI performs local, read-only SMART assessments. It does not repair disks, modify firmware or scan the contents of personal files.

Do not share drive serial numbers or other personal information when submitting feedback or diagnostic screenshots.

## Limitations

- AI anomaly scores are not failure probabilities.
- An absence of warnings does not guarantee drive health.
- HDD anomaly detection requires a supported exact model and sufficient SMART data.
- SSD assessments currently rely on SMART indicators rather than trained AI models.
- This application is an experimental public beta, not a replacement for professional diagnostics or backups.

Always maintain verified backups of important data.

## Feedback and Bug Reports

DriveGuard AI is currently undergoing public beta testing.

If you try the application, please share your experience, including:

- Drive manufacturer and model
- Drive type
- Whether scanning worked successfully
- Interface usability
- Errors or unexpected behavior
- Suggested improvements

[Submit feedback or report an issue](https://github.com/sasmithapasindu/DriveGuard-AI/issues)

## Roadmap

- [x] Model-specific HDD anomaly detection
- [x] Live SMART scanning
- [x] SATA and NVMe SSD diagnostics
- [x] Liquid glass dashboard
- [x] Drive identity mismatch detection
- [x] Public beta release
- [ ] Real-world user evaluation
- [ ] Standalone Windows installer
- [ ] SSD-specific AI model research

## Academic Project

Developed as a final project for the **Rysera STEM AI Explorer** program.

**Developer:** Sasmitha Pasindu

---

<div align="center">

**DriveGuard AI**

Intelligent diagnostics. Informed decisions.

</div>
