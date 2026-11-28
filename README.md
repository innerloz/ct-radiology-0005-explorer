# Interactive 3D CT Radiology Explorer & PACS Scan Viewer (`CASE-0005`)

**Live Interactive Website:** https://innerloz.github.io/ct-radiology-0005-explorer/

A dedicated radiology-grade 3D CT PACS Scan Viewer and interactive, evidence-backed radiology report generated and adversarially audited by a multi-agent AI radiology swarm.

## Original Prompt

> *"swarm Take a look at the most recent .nii file in the downloads folder, which should be a CT scan, and do a very detailed radiology assessment of this CT scan in as much detail as possible, covering all aspects of the scan and all aspects of the anatomy. For each finding, make sure you give some justification, also some references, and screenshots for explaining the finding in more detail and backing it with evidence. Once you have done this very detailed analysis and report, I want you to make the report, but also then I want you to create a new quick website that is interactive and lets me explore the scan and the report in a more easy and user-friendly way. So I want both a report and a user-friendly website that's an interactive way you can explore the scan and the top findings and all of the findings, also even if the minor ones. And also I want a short executive summary. So lots of things there to do, but make sure you really do think hard and do an expert radiology assessment of the CT scan that is evidence-backed."*

## Highlights

- **Dedicated PACS Scan Viewer ↔ Radiology Report Mode Toggle:** Switch seamlessly with zero reload between a full-viewport black-background radiology workstation (`#pacs`) and the full interactive Radiology Report (`Executive Summary`, `Interactive Explorer`, `Full Report`, `Evidence Gallery`).
- **Radiology-Grade PACS Workstation:** `1×1`, `3-Up MPR`, and `2×2 MIP` layouts; real-time `Thin / MIP / MinIP / Avg` slab projection (`3–25 mm`); drag Window/Level + 8 clinical presets (including Narrow Renal Mass `W170/L100` and Calcium `W1200/L350`); Circular ROI HU probe (`Area mm²`, Mean ± SD, Median, Min/Max HU); multi-caliper `mm` ruler; Cine playback; grayscale invert; Clean Diagnostic View (`H`); and a collapsible compact **Findings Navigator** pane filtered by Certainty Tier.
- **Lossless 3D CT Streaming in Browser:** Instant `256 × 256 × 352` preview upgrading smoothly in parallel chunks to lossless native `512 × 512 × 352` Hounsfield Units (0 HU error vs source NIfTI).
- **Adversarially Audited 26-Finding Registry with Certainty Tiers:**
  - **19 Definite (Certain)** • **4 Probable (Needs Confirmation)** • **3 Uncertain / Borderline (Over-Calls Downgraded)**
  - **Major Priority (`REN-05`, Probable):** Exophytic `18.1 × 16.2 × 12.6 mm` solid left lateral renal cortical mass (`cT1a cN0 cM0`, R.E.N.A.L. `6x`, `101.7 HU` core vs `135–149 HU` cortex) requiring dedicated multiphasic renal MRI/CT.
  - **Second-Pass QA Audit Transparency:** Unmasked 2 new findings (`THX-08` multifocal left subclavian/vertebral ostium plaque, `MSK-08` congenital bifid ossified xiphoid variant) + an ostial/proximal RCA plaque inside `THX-01`, and transparently scrubbed 3 over-called/false-positive sub-claims (`MSK-06` bilateral AC joint OA, `THX-05` left apical bleb, and `ABD-01` hepatomegaly label refuted by normal `~1.5 L` 3D liver volume).
- **Evidence-Backed Report & Gallery:** 34 publication-grade annotated multiplanar figures with lightbox viewer and 64 verified PubMed/DOI references.

*Disclaimer: AI-assisted radiology analysis generated from a de-identified volumetric NIfTI CT scan without clinical history or formal DICOM context; for educational and analytical exploration only, not a substitute for clinical medical advice.*
