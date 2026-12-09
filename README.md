# Internal Marks Calculator

A clean, single-page web application for calculating college internal marks (out of 40), checking external exam eligibility, saving multiple subjects in the browser, and exporting results as a PNG image or PDF report.

**Live Demo:** https://paneethsai.github.io/internal_marks_calculator/

## Features

- **40-Mark Internal Calculation:** Computes AAT (15), weighted Mid Exams (20), and Attendance (5) marks automatically.
- **Pass / Fail Eligibility Check:** Displays both the rounded and exact internal score alongside a visual pass-threshold bar and external exam eligibility status (`>= 20 / 40`).
- **Save Multiple Subjects:** Store, edit, and remove multiple subject results locally using `localStorage` persistence.
- **Image & PDF Export:** Download a compact, print-ready internal marks sheet as a PNG image (`internal-marks-report.png`) or PDF (`internal-marks-report.pdf`).
- **Fast Keyboard Navigation:** Move smoothly across input fields using `Enter`, `ArrowDown`, and `ArrowUp`.
- **Inline Validation:** Prevents empty entries, negative marks, and out-of-range values without pop-up alerts.

## Calculation & Pass/Fail Criteria

### Marks Breakdown (Total = 40)

| Component | Input Range | Formula | Max Marks |
| :--- | :--- | :--- | ---: |
| **AAT** | AAT-1 & AAT-2 (`0–10` each) | `((AAT-1 + AAT-2) / 2) * 1.5` | 15 |
| **Mid Exams** | Mid-1 & Mid-2 (`0–30` each) | `(0.75 * Higher + 0.25 * Lower) * (20 / 30)` | 20 |
| **Attendance** | Percentage (`0–100%`) | Slab-based (see table below) | 5 |

### Attendance Slabs

| Attendance Percentage | Marks Awarded |
| :--- | ---: |
| `>= 90%` | 5 |
| `85% – 89%` | 4 |
| `80% – 84%` | 3 |
| `75% – 79%` | 2 |
| `< 75%` | 0 |

### Eligibility Rule

- **Pass / Eligible For Externals:** Final internal marks `>= 20 / 40`
- **Fail / Not Eligible For Externals:** Final internal marks `< 20 / 40`

## Tech Stack

- **HTML5 & Vanilla JavaScript** (single self-contained file, zero build step)
- **Tailwind CSS** (via CDN)
- **Lucide Icons** (via CDN)
- **jsPDF** & **HTML5 Canvas** (for PDF and PNG report exports)

## Run Locally

1. Download or clone the repository.
2. Open `index.html` directly in any modern web browser.

## Developer

Developed by **Paneeth Sai**
