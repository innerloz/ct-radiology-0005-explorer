# Interactive 3D CT Radiology Explorer (`CASE-0005`)

**Live Interactive Website:** https://innerloz.github.io/ct-radiology-0005-explorer/

An interactive multi-planar 3D CT PACS workstation and comprehensive, evidence-backed radiology report generated autonomously by a 5-specialist multi-agent AI swarm from a single prompt.

## Original Prompt

> *"swarm Take a look at the most recent .nii file in the downloads folder, which should be a CT scan, and do a very detailed radiology assessment of this CT scan in as much detail as possible, covering all aspects of the scan and all aspects of the anatomy. For each finding, make sure you give some justification, also some references, and screenshots for explaining the finding in more detail and backing it with evidence. Once you have done this very detailed analysis and report, I want you to make the report, but also then I want you to create a new quick website that is interactive and lets me explore the scan and the report in a more easy and user-friendly way. So I want both a report and a user-friendly website that's an interactive way you can explore the scan and the top findings and all of the findings, also even if the minor ones. And also I want a short executive summary. So lots of things there to do, but make sure you really do think hard and do an expert radiology assessment of the CT scan that is evidence-backed."*

## Highlights

- **Lossless 3D CT Streaming in Browser:** Instant `256 × 256 × 352` preview upgrading smoothly in parallel chunks to lossless native `512 × 512 × 352` Hounsfield Units (0 HU error vs source NIfTI).
- **Synchronized Tri-Planar MPR Workstation:** Axial, Coronal, and Sagittal views with live HU cursor probe, local ROI mean±SD, 2-point physical mm ruler, 6 radiology Window/Level presets + custom sliders, C6–L5 Vertebral Level quick-jump HUD, and clickable color-coded finding overlays.
- **23 Harmonized Findings (All Severity Tiers):** 0 Critical/Major malignancies, 6 Moderate actionable findings, 9 Minor findings, 4 Benign Incidental findings, and 4 Anatomical Variants/Diagnostic Pitfalls.
- **Evidence-Backed Report & Gallery:** 22 publication-grade annotated multiplanar figures with lightbox viewer and 55 verified PubMed/DOI references.

*Disclaimer: AI-assisted radiology analysis generated from a de-identified volumetric NIfTI CT scan without clinical history or formal DICOM context; for educational and analytical exploration only, not a substitute for clinical medical advice.*
