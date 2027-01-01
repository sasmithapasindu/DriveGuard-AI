<div align="center">

# DriveGuard AI

### Intelligent HDD Diagnostics and Anomaly Detection

![Version](https://img.shields.io/badge/Version-1.0.0--beta.2-14b8a6?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows)
![Installer](https://img.shields.io/badge/Installer-Standalone-14b8a6?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Public_Beta-orange?style=for-the-badge)

Understand your storage devices before problems become critical.

[![Download DriveGuard AI](https://img.shields.io/badge/Download-DriveGuard_AI-14b8a6?style=for-the-badge&logo=github)](https://github.com/sasmithapasindu/DriveGuard-AI/releases/download/v1.0.0-beta.2/DriveGuard_AI_Setup_v1.0.0-beta.2.exe)

**Windows 10 / 11 · 64-bit · No separate Python installation required**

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
- **Drive Identity Comparison** — Detect discrepancies between physical labels and electronically reported model identities.
- **Windows Diagnostic Fallback** — Retrieve limited storage information when full SMART access is unavailable.
- **Liquid Glass Interface** — Modern, responsive and user-friendly dashboard.
- **Report Export** — Export diagnostic assessments as CSV files.
- **Local Processing** — Assess drives on your own computer using read-only SMART queries.
- **Standalone Windows Installer** — Bundled Python runtime, smartmontools and application dependencies.
- **Automatic Permission Requests** — Request administrator permission for full SMART access.
- **Automatic Browser Launch** — Open the dashboard automatically after launching the application.

---

## What's New in v1.0.0-beta.2

- Standalone Windows installation wizard.
- Simplified installation process.
- Bundled Python runtime and dependencies.
- Integrated smartmontools.
- Automatic administrator permission requests.
- Custom DriveGuard AI application icon.
- Desktop and Start menu shortcuts.
- Improved drive identification.
- Limited Windows diagnostic fallback.
- Automatic local dashboard launch.

No separate Python installation, manual dependency installation or ZIP extraction is required.

---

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

The anomaly flag rate represents the proportion of independent test drives identified as unusual. It does not represent failure prediction accuracy or a failure probability.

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

Actual SMART accessibility depends on the storage device, controller, driver and system permissions.

---

## Download and Installation

### System Requirements

- Windows 10 or Windows 11 (64-bit).
- Administrator permission for full SMART diagnostics.
- Sufficient free storage space for installation.

Python, smartmontools and the necessary application dependencies are included in the installer.

### Getting Started

1. Download the [DriveGuard AI Windows Installer](https://github.com/sasmithapasindu/DriveGuard-AI/releases/download/v1.0.0-beta.2/DriveGuard_AI_Setup_v1.0.0-beta.2.exe).
2. Run the downloaded installer.
3. Complete the installation wizard.
4. Launch DriveGuard AI from the desktop or Start menu shortcut.
5. Approve the administrator permission request if you trust the application.
6. Wait for the dashboard to open automatically.
7. Select **Scan drive** and choose a connected storage device.

### Verify the Download

A SHA-256 checksum is provided alongside the installer for download integrity verification.

[Download SHA-256 Checksum](https://github.com/sasmithapasindu/DriveGuard-AI/releases/download/v1.0.0-beta.2/DriveGuard_AI_Setup_v1.0.0-beta.2.exe.sha256.txt)

The installer is currently unsigned. Windows may display a security warning. Verify the download source and checksum before proceeding. Do not disable Windows security protections.

### Troubleshooting

- Keep the diagnostic server window open while using DriveGuard AI.
- If the browser does not open automatically, use the local URL displayed in the diagnostic server window.
- Administrator permission may be required for full SMART access.
- Some storage controllers and drivers may restrict SMART accessibility.
- Windows fallback diagnostics provide limited information when full SMART data cannot be retrieved.
- Close the diagnostic server window to stop the application.
- Report unexpected errors through GitHub Issues.

### Uninstallation

DriveGuard AI can be removed through Windows Settings under Installed Apps or through its Start menu uninstaller.

---

## Technologies Used

- Python
- Streamlit
- Scikit-learn
- Isolation Forest
- LightGBM
- Pandas
- NumPy
- smartmontools
- PyInstaller
- Inno Setup
- HTML and CSS

## Privacy and Safety

DriveGuard AI performs local, read-only SMART assessments.

The application does not repair disks, modify firmware or scan the contents of personal files.

Administrator permission is requested to access storage diagnostic information. If permission is declined, limited diagnostic functionality may still be available.

Do not share drive serial numbers or other personal information when submitting feedback, diagnostic reports or screenshots.

## Limitations

- AI anomaly scores are not failure probabilities.
- An absence of warnings does not guarantee drive health.
- HDD anomaly detection requires a supported exact model and sufficient SMART data.
- SSD assessments currently rely on SMART indicators rather than trained AI models.
- Physical label comparison cannot authenticate hardware or verify its history.
- Windows fallback information is not equivalent to full SMART diagnostics.
- Independent Windows compatibility testing is ongoing.
- DriveGuard AI is an experimental public beta, not a replacement for professional diagnostics or backups.

**Always maintain verified backups of important data.**

---

## Feedback and Bug Reports

DriveGuard AI is currently undergoing public beta testing.

If you try the application, please share your experience, including:

- Drive manufacturer and model.
- Drive type.
- Windows version.
- Whether installation completed successfully.
- Whether direct scanning worked successfully.
- Interface usability.
- Errors or unexpected behavior.
- Suggested improvements.

[Submit feedback or report an issue](https://github.com/sasmithapasindu/DriveGuard-AI/issues)

## Roadmap

- [x] Model-specific HDD anomaly detection
- [x] Live SMART scanning
- [x] SATA and NVMe SSD diagnostics
- [x] Liquid glass dashboard
- [x] Drive identity mismatch detection
- [x] Public beta release
- [x] Standalone Windows installer
- [x] Automatic administrator permission requests
- [x] Custom application icon
- [x] Windows diagnostic fallback
- [ ] Broader Windows compatibility testing
- [ ] Real-world user evaluation
- [ ] SSD-specific AI model research

## Release History

| Version | Description |
|---|---|
| [v1.0.0-beta.2](https://github.com/sasmithapasindu/DriveGuard-AI/releases/tag/v1.0.0-beta.2) | Windows Installer Edition — Recommended |
| [v1.0.0-beta.1](https://github.com/sasmithapasindu/DriveGuard-AI/releases/tag/v1.0.0-beta.1) | First public desktop preview — Superseded |

## Academic Project

Developed as a final project for the **Rysera STEM AI Explorer** program.

The project explores the practical application of machine learning and storage device diagnostic technologies to identify unusual storage device behavior.

**Developer:** Sasmitha Pasindu

---

<div align="center">

**DriveGuard AI**

*Intelligent diagnostics. Informed decisions.*

</div>
