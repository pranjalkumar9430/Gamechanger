# LPU Student ID Card Reissue Portal

A web-based portal for Lovely Professional University students to apply for a Student ID Card replacement or reissue. Built as part of the **CSE326 – Internet Programming** course project.

**Live Site:** [https://pranjalkumar9430.github.io/Gamechanger/](https://pranjalkumar9430.github.io/Gamechanger/)

---

## Project Overview

When a student loses or damages their ID card, this portal helps them:
- Read the guidelines and required documents before applying
- Fill and submit an ID card reissue application online
- Instantly receive a printable confirmation receipt with an Application ID
- Track their application through a 4-stage status pipeline

---

## Features

- **General Instructions** – Explains reissue reasons (Lost, Damaged, Defaced), required documents, and collection details
- **Application Form** – Collects student details, reason for reissue, and processing preference with live fee calculation
- **Form Validation** – Shows alert popups for any missing required fields before allowing submission
- **Confirmation Receipt** – Generates a unique Application ID and displays a full printable receipt
- **Status Tracker** – 4-stage pipeline: Submitted → Payment Verified → Printing → Ready for Collection
- **Fee Structure Table** – Clear breakdown of Standard (₹200) and Urgent (₹500) processing options
- **Contact & Helpdesk** – Office location, email, and phone details for student support
- **Responsive Design** – Works on desktop and mobile screens

---

## Project Structure

```
Gamechanger/
├── index.html                          ← Root redirect page (GitHub Pages entry point)
└── gamechanger/
    └── student-id-reissue/
        ├── index.html                  ← Main portal page
        ├── style.css                   ← All CSS styling
        ├── script.js                   ← JavaScript functionality
        └── lpu-logo.jpg                ← University logo
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure using semantic tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<fieldset>`, `<footer>`) |
| CSS3 | Styling, Flexbox layout, media queries for responsiveness |
| JavaScript | Form validation, fee calculation, receipt generation, status tracker |

---

## How to Run Locally

1. Clone the repository:
   ```
   git clone https://github.com/pranjalkumar9430/Gamechanger.git
   ```
2. Navigate to the project folder:
   ```
   cd Gamechanger/gamechanger/student-id-reissue
   ```
3. Open `index.html` directly in your browser, or start a local server:
   ```
   python -m http.server 8000
   ```
4. Open `http://localhost:8000` in your browser.

---

## Team

Developed by a team of 3 as part of **CSE326 – Internet Programming**, Lovely Professional University.

---

## Disclaimer

This is a student project created for educational purposes only. It is not affiliated with or an official portal of Lovely Professional University.
