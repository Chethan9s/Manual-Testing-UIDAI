# Aadhaar Application – Manual Testing & QA Documentation

## 📌 Project Overview

This repository contains the manual testing artifacts, test case execution suites, and defect documentation for the **Aadhaar Application (My Aadhaar Portal)**. The objective of this QA project is to validate core user journeys, navigation flows, authentication services, appointment booking, and location-based centre search functionalities to ensure reliability, usability, and compliance with functional requirements.

## 📂 Repository Structure

* `Project TestCases.xlsx` – Comprehensive test suite covering Functional, Integration, and User Acceptance Testing (UAT) scenarios with execution statuses.

* `Defect Report.docx` – Detailed bug reports with reproduction steps, expected vs. actual results, severity/priority classifications, and UI screenshots.

* `README.md` – Project overview, test summary, and defect highlights.

## 🧪 Testing Scope & Modules Covered

Manual testing was conducted across the following key modules of the Aadhaar portal:

1. **Address & Demographic Updates (`TC-AD-*`)**

   * Navigation from the *Updates Details* page to the *Address Update* portal.

   * Redirection to Aadhaar OTP login authentication.

2. **Authentication & OTP Services (`INT-*`)**

   * Login via Aadhaar number and Captcha validation.

   * End-to-end OTP generation, SMS delivery latency, and session verification.

3. **Appointment Booking & Centre Locator (`INT-*`, `UAT-*`)**

   * Searching for authorized Aadhaar Seva Kendras by city, valid pincode (e.g., `560045`), or current location.

   * Retrieving appointment slot availability and centre details.

## 📊 Defect Summary Report

During test execution, **5 major defects** were identified and logged across Functional, Integration, and UAT phases:

| Defect ID | Test Case ID | Module / Page | Defect Summary | Priority | Severity | Status | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **TC-AD-001** | `TC_AD_10` | Updates Details / Address Update | Clicking Address Update redirects to OTP login with an immediate *"Session Expired! Please try again later."* error and broken captcha image. | High | Medium | **Fail** | 
| **TC-INT-004** | `INT-004` | My Aadhaar Login / OTP Auth | OTP is received after a significant delay, rendering it expired/unusable for authentication. | High | High | **Fail** | 
| **TC-INT-010** | `INT-010` | Appointment Booking / Availability | Searching valid pincodes displays *"No Aadhaar Centres Found"* and fails to load appointment data. | High | High | **Fail** | 
| **TC-INT-011** | `INT-011` | Centre Locator / Location Service | Location service fails to retrieve centre information for valid pincodes/cities. | High | High | **Fail** | 
| **TC-UAT-006** | `UAT-006` | Find Aadhaar Centre | Resident is unable to view nearby Aadhaar centres using selected or current location data. | High | High | **Fail** | 

## 🔍 Key Observations & Root Cause Highlights

* **Session & Captcha Handling (`TC-AD-001`):** Premature session timeout triggers upon redirection from the Updates Details page, accompanied by a failure to render the Captcha graphic.

* **Third-Party Gateway Latency (`TC-INT-004`):** Delays in the SMS/OTP gateway cause tokens to exceed their validity window before reaching the user.

* **Location & Database API Failures (`TC-INT-010`, `TC-INT-011`, `TC-UAT-006`):** Queries to the Aadhaar Seva Kendra database return empty result sets (`"No Aadhaar Centres Found"`) even for active urban pincodes.

## 🛠️ Tools & Methodology

* **Testing Type:** Black-Box Manual Testing (Functional, Integration, System, and UAT)

* **Test Management:** Microsoft Excel (`Project TestCases.xlsx`)

* **Defect Tracking & Reporting:** Microsoft Word (`Defect Report.docx`) with visual UI evidence

* **Environment:** Web Browser (Desktop) – My Aadhaar Portal

## 🚀 How to Use These Artifacts

1. Open **`Project TestCases.xlsx`** to review the complete list of test scenarios, preconditions, test data, and pass/fail execution metrics.

2. Refer to **`Defect Report.docx`** for step-by-step reproduction instructions and annotated screenshots corresponding to each failed test case ID.

---

## 👤 Author & Copyright

**Author:** [Chethan S U]  
© 2026 [Chethan S U]. All Rights Reserved.
