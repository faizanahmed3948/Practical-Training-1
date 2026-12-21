# Practical Training — Green Spring Recycling LLC

**Practical Training Final Report (Course 1502490)**
Department of Computer Engineering, College of Computing and Informatics
University of Sharjah — Summer Semester, Academic Year 2025–2026

[![Status](https://img.shields.io/badge/status-Completed-brightgreen)]()
[![Hours](https://img.shields.io/badge/hours-240%2F240-blue)]()
[![Organization](https://img.shields.io/badge/organization-Green%20Spring%20Recycling-2E7D32)]()

> Eight weeks / 240 hours of full-stack development, cloud integration, and hardware bring-up at an e-waste recycling company — resulting in two fully deployed production web applications, still in active use by the company today.

<p align="center">
  <img src="images/certificate-of-completion.jpg" width="700" alt="Certificate of Internship Completion — Green Spring Recycling"/>
</p>

---

## The short version

I started with a circuit board that wouldn't show a picture. I finished with two web apps that a company uses every day.

| 240 hours | 2 live apps | 1 label printer | 1 barcode scanner |
|:---:|:---:|:---:|:---:|
| on site in Dubai | built from scratch | printing from the browser | reading every box |

<p align="center">
  <img src="images/certificate-desk-preview.jpg" width="410" alt="The certificate app with its live preview"/>
  <img src="images/zajil-dashboard.png" width="410" alt="The inventory dashboard with live totals and recent activity"/>
</p>
<p align="center"><i>Left: recycling certificates that fill in as you type. Right: every box in the warehouse, live.</i></p>

### Seven bugs, seven lessons

Something broke every single week. This is what was really wrong each time:

| Week | What I saw | What it really was |
|:---:|---|---|
| 1 | A new Jetson Nano with a blank screen | The HDMI cable was plugged in too early |
| 2 | Certificates that never arrived by email | The pictures were too big to send |
| 3 | Scanned barcodes that matched nothing | Records were saved under names, not barcodes |
| 4 | The same label printed twice | A loop that counted wrong |
| 5 | Monthly totals that didn't add up | A 4-hour time zone difference |
| 6 | Labels cut in half on big print runs | Boxes with a fixed height on A4 paper |
| 7 | A label printer that ignored me | The browser was sending it an ordinary page, not a label |

The full story of each one is in the [weekly log](#weekly-training-log).

---

## Trainee Information

| Field | Details |
|---|---|
| Student | Ahmed Faizan Maqsood Ahmed (U22200482) |
| Training Organization | Green Spring Recycling LLC, Dubai Investment Park 2, UAE |
| Site Supervisor | Yasir Jilani |
| Training Period | 08 June 2026 – 26 July 2026 |
| Total Hours | 240 hours across 8 weeks |
| Course | Practical Training (1502490), Dept. of Computer Engineering |

---

## Table of Contents

- [The short version](#the-short-version)
- [Executive Summary](#executive-summary)
- [Organization Overview](#organization-overview)
- [Role & Program Alignment](#role--program-alignment)
- [Weekly Training Log](#weekly-training-log)
- [Systems Built](#systems-built)
- [Cumulative Skills Development](#cumulative-skills-development)
- [Tools & Technologies Mastered](#tools--technologies-mastered)
- [Challenges & Problem-Solving](#challenges--problem-solving)
- [Organization Evaluation](#organization-evaluation)
- [Conclusion & Self-Assessment](#conclusion--self-assessment)
- [Full Report](#full-report)
- [References](#references)

---

## Executive Summary

This training documents eight weeks at **Green Spring Recycling LLC**, an e-waste recycling and materials recovery company in Dubai Investment Park 2, UAE, from **08 June to 26 July 2026** (240 hours, supervised by Yasir Jilani).

Two fully deployed, production web applications were designed and built from scratch:

1. **Green Spring Recycling Certificate Management System** ([greenspringcertificates.netlify.app](https://greenspringcertificates.netlify.app)) — lets staff log customer drop-offs, generate branded Certificates of Responsible Recycling with a live preview, and email them automatically via EmailJS. Supports Google SSO, Microsoft SSO, and email/password login.

2. **Zajil Fiber Glass Inventory & Order Management Platform** ([zajilfiber.netlify.app](https://zajilfiber.netlify.app)) — the larger system, providing real-time inventory tracking (Firebase Firestore), role-based authentication, order management for delivery clients (Noon, Talabat, Deliveroo, Careem), automatic barcode/QR label generation, payment and revenue tracking with CSV export, a multi-chart analytics dashboard, an audit history log, a billing/invoice module, and a full Progressive Web App layer for mobile install and offline use. In the final week, it gained a responsive mobile UI and hardware integration with a **Zebra ZP450 thermal label printer** and a **USB barcode scanner** — a complete hardware-integrated order management workflow.

The training also included **NVIDIA Jetson Nano** and **OAK-D camera** hardware documentation for a planned AI-powered e-waste sorting system — later carried forward as my Senior Design Project (BatteryNet, first called EBDDS).

Work throughout applied and strengthened knowledge from **1502316 Software Engineering**, **1502338 Computer Communications and Networks**, **1502431 Database Systems**, and **0402231 Computer Organization and Architecture**.

## Organization Overview

Green Spring Recycling LLC specializes in responsible collection, processing, and disposal of electronic waste — computers, mobile devices, batteries, and industrial electronics — under UAE environmental regulations. It holds **ISO 14001, ISO 45001, and ISO 9001** certifications, and operates both a production facility (physical disassembly and box-packaging) and an office where internal software tools are developed. I was embedded in the technical team, contributing web development, hardware integration, and IT support with direct operational impact.

## Role & Program Alignment

| CE Program Field | Course Reference | How It Was Applied |
|---|---|---|
| Software Engineering | 1502316 | Designed and deployed two production web applications end-to-end |
| Computer Communications & Networks | 1502338 | Firebase APIs, EmailJS, PWA Service Workers, SSO auth, real-time sync |
| Database Systems | 1502431 | Firestore NoSQL schema design, queries, real-time synchronization |
| Computer Organization & Architecture | 0402231 | Jetson Nano bring-up, OS flashing, Zebra ZP450 hardware integration |

## Weekly Training Log

| Week | Dates | Hours | Cumulative | Focus |
|---|---|---|---|---|
| 1 | 08–14 Jun 2026 | 32 | 32 | Jetson Nano + OAK-D hardware bring-up, JetPack OS flashing; Java inventory app barcode module improvements |
| 2 | 15–21 Jun 2026 | 28 | 60 | Certificate Management System — branding, live preview, Firebase Auth (Google/Microsoft SSO), EmailJS delivery |
| 3 | 22–28 Jun 2026 | 26 | 86 | Zajil Fiber Glass — Firestore schema, role-based Auth, core inventory module, ZXing JS barcode scanning |
| 4 | 29 Jun–05 Jul 2026 | 48 | 134 | Orders module, Stickers (barcode label generator), Sales & Revenue dashboard |
| 5 | 06–12 Jul 2026 | 48 | 182 | Analytics dashboard, Dashboard home page, hardware maintenance (CPU thermal inspection) |
| 6 | 13–19 Jul 2026 | 36 | 218 | PWA support (manifest + Service Worker), print stylesheet fixes for barcode labels |
| 7 | 20–26 Jul 2026 | 22 | 240 | Zebra ZP450 + scanner hardware integration, dual QR/barcode labels, mobile UI, Audit History, Billing/Invoice module |

**Total: 240 / 240 hours completed, 08 June – 26 July 2026.**

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2E7D32"}}}}%%
xychart-beta
    title "Hours worked each week"
    x-axis ["Week 1", "Week 2", "Week 3", "Week 4", "Week 5", "Week 6", "Week 7"]
    y-axis "Hours" 0 --> 50
    bar [32, 28, 26, 48, 48, 36, 22]
```

### Week 1 — Hardware Bring-Up

*The board with a blank screen.*

<p align="center">
  <img src="images/jetson-nano-unboxing.jpg" width="380" alt="NVIDIA Jetson Nano Developer Kit unboxed"/>
  <img src="images/oak-d-camera.jpg" width="380" alt="OAK-D Stereo Depth + AI Camera"/>
</p>

Received and documented the NVIDIA Jetson Nano Developer Kit and OAK-D stereo depth camera, performed the full JetPack OS flashing procedure (SHA256 checksum verification, Balena Etcher SD write), and confirmed GPU recognition via `nvidia-smi`. In parallel, reviewed the company's existing Java-based inventory app, improved barcode input validation, and reconciled a physical stock count of ~60 SKUs.

> **Challenge:** Jetson Nano produced no video output on first power-on.
> **Root cause:** HDMI connected before boot completion caused display negotiation to fail.
> **Solution:** Re-flashed the SD card, verified the image checksum, and connected HDMI only after the power LED confirmed boot.

### Week 2 — Certificate Management System

*The emails that never arrived.*

<p align="center">
  <img src="images/certificate-system-login.jpg" width="380" alt="Certificate System login page"/>
  <img src="images/certificate-desk-preview.jpg" width="380" alt="Certificate Desk with live preview"/>
</p>

Built the full front-end in HTML/CSS/JavaScript with the company's complete branding (logo, R2v3 mark, ISO badges, QR code), a live certificate preview that updates as staff type, Firebase Authentication (Google SSO, Microsoft SSO, email/password), and EmailJS for server-free automated delivery. A Drop-Off Log records every certificate issued.

> **Challenge:** Certificate images were too large for EmailJS, causing delivery failures.
> **Root cause:** Certificates rendered at 300 DPI exceeded the EmailJS free-tier payload limit.
> **Solution:** Reduced delivery resolution to 96 DPI and embedded the image as base64 inline in the email template.

### Week 3 — Zajil Fiber Glass Foundation

*Teaching a browser to scan.*

<p align="center">
  <img src="images/zajil-signup.png" width="380" alt="Zajil Fiber Glass sign-up page"/>
</p>

Designed the Firestore schema (`users`, `boxes`, `orders` collections), implemented role-based Authentication with Admin/Staff distinction, and built the core inventory module. Integrated ZXing JS for camera-based barcode scanning directly in the browser.

> **Challenge:** Scanned barcodes didn't match the correct Firestore documents.
> **Root cause:** Document IDs were set by product name, but scanned barcodes returned numeric strings.
> **Solution:** Switched lookups to query a dedicated barcode field on every document.

### Week 4 — Orders, Stickers & Revenue

*One order in, every label out.*

<p align="center">
  <img src="images/zajil-orders.jpg" width="380" alt="Zajil Fiber Glass Orders page"/>
  <img src="images/zajil-stickers.png" width="380" alt="Zajil Fiber Glass Stickers page"/>
</p>
<p align="center">
  <img src="images/zajil-sales-revenue.png" width="600" alt="Zajil Fiber Glass Sales & Revenue dashboard"/>
</p>

Implemented the Orders module (multi-platform: Noon, Talabat, Deliveroo, Careem — unique order IDs, payment status tracking), the Stickers module (auto-generates one unique barcode label per box via JsBarcode), and the Sales & Revenue dashboard (total revenue, monthly chart, per-client breakdown, exportable orders table).

> **Challenge:** Barcode label generation produced duplicate labels for large orders.
> **Root cause:** A loop counter bug duplicated some labels while skipping others.
> **Solution:** Rewrote the logic using a platform prefix + order date + zero-padded sequential index, each stored as its own Firestore document.

### Week 5 — Analytics & Dashboard

*The case of the missing boxes.*

<p align="center">
  <img src="images/zajil-analytics.png" width="380" alt="Zajil Fiber Glass Analytics dashboard"/>
  <img src="images/zajil-dashboard.png" width="380" alt="Zajil Fiber Glass Dashboard home page"/>
</p>

Built the Analytics dashboard (KPI cards, inventory breakdown donut, boxes-by-client bar chart, monthly production trend — all from live Firestore `onSnapshot` listeners) and the Dashboard home page (real-time summary cards, timestamped activity feed). Also inspected a workstation's CPU cooling system and recommended a thermal paste replacement.

> **Challenge:** The Monthly Production chart showed incorrect totals.
> **Root cause:** JavaScript's local-timezone `Date` object miscounted late-day boxes across UAE's UTC+4 offset.
> **Solution:** Explicitly calculated month boundaries using the UTC+4 offset for all timestamp comparisons.

### Week 6 — Progressive Web App

*A website that installs like an app.*

<p align="center">
  <img src="images/netlify-deployment.png" width="600" alt="Netlify deployment confirmation for zajilfiber.netlify.app"/>
</p>

Added a Web App Manifest and a Service Worker (Cache API) for offline use and mobile installability, with a custom install banner for Android/iOS. Rewrote the barcode label print stylesheet using CSS Grid with `@page` rules, verified for 10/25/50-label print runs.

> **Challenge:** Labels were cut off or misaligned for print runs of 25+.
> **Root cause:** Fixed-height label containers overflowed on multi-page A4 prints.
> **Solution:** Rebuilt the print stylesheet with CSS Grid auto-fill and `@page` margin rules.

### Week 7 — Hardware Integration & Final Delivery

*The printer that wouldn't listen.*

<p align="center">
  <img src="images/zebra-printer-scanner.jpg" width="500" alt="Zebra ZP450 thermal printer and USB barcode scanner"/>
</p>

Completed the platform with real hardware integration: installed the Zebra ZP450 driver, connected the thermal label printer and a USB barcode scanner directly to the application, and added dual QR + barcode labels (QR for mobile camera lookup, barcode for the physical scanner). Built a fully responsive mobile UI synced to the same Firestore backend, a tamper-free Audit History log (filterable, searchable, exportable), and a Billing & Invoice module.

> **Challenge:** The Zebra ZP450 wasn't receiving print jobs correctly.
> **Root cause:** The browser's native print API sent a standard document job instead of a correctly dimensioned (4"×6") thermal label job.
> **Solution:** Configured the app to send labels as sized HTML print frames matching the ZP450's physical dimensions, with matching CSS `@page` rules and driver-level DPI configuration.

## Systems Built

| System | Stack | Status |
|---|---|---|
| **Green Spring Recycling Certificate Management System** | HTML/CSS/JS, Firebase Auth (Google/Microsoft SSO, email/password), EmailJS | Live at `greenspringcertificates.netlify.app` |
| **Zajil Fiber Glass Inventory & Order Management Platform** | Firebase Firestore, role-based Firebase Auth, ZXing JS, JsBarcode, qrcode.js, Chart.js, PWA (manifest + Service Worker), Zebra ZP450 + USB scanner hardware integration | Live at `zajilfiber.netlify.app` |

Full project documentation and both codebases were handed over to Green Spring Recycling at the end of training — this repository documents the *process and outcomes*, not the proprietary source code.

## Cumulative Skills Development

| Skill Area | Week 1 (Entry) | Week 7 (Exit) |
|---|---|---|
| Full-stack web development | Basic HTML/CSS, no production experience | Built and deployed two production apps independently |
| Firebase / Cloud databases | No prior experience | Proficient: Firestore CRUD, real-time listeners, multi-provider Auth |
| PWA development | No prior knowledge | Implemented manifest, Service Worker Cache API, cross-platform install |
| Barcode + QR systems | Academic awareness only | ZXing scanning + JsBarcode + QR dual-format labels in production |
| Hardware integration | Theoretical knowledge | Zebra ZP450 driver install, print config, USB scanner integration |
| Mobile / responsive design | Limited mobile CSS experience | Full mobile UI with shared CSS synced to the same Firestore backend |
| Analytics / data visualization | No Chart.js experience | Real-time multi-chart dashboard from live Firestore data |
| Audit & compliance logging | No prior experience | Tamper-free, Firebase-backed audit log with filter/search/export |

## Tools & Technologies Mastered

`HTML5` `CSS3` `JavaScript (ES2022)` `Firebase Firestore` `Firebase Authentication` `EmailJS` `JsBarcode` `ZXing JS` `qrcode.js` `Chart.js` `PWA (Manifest + Service Worker)` `Zebra ZP450 + driver` `Git` `Netlify` `NVIDIA Jetson Nano / OAK-D`

## Challenges & Problem-Solving

**Most significant challenge:** the Zebra ZP450 printer integration in Week 7, which spanned three layers simultaneously — the browser's print API, the CSS print stylesheet, and the Windows driver configuration — making it the most technically demanding debugging task of the training.

**Problem-solving approach developed:** matured from trial-and-error into a structured four-step method — *reproduce consistently → isolate the minimum code path → hypothesize root cause before changing anything → apply the fix and verify.* This measurably reduced debugging time on later, more complex issues.

**Key lesson:** test on real devices and real hardware from the first iteration — the iOS PWA install flow, barcode print alignment, the Firestore timezone bug, and the Zebra ZP450 integration were all invisible during desktop-only testing.

## Organization Evaluation

Tasks were technically meaningful with direct operational impact — both systems are actively used by the company. Supervision from Yasir Jilani provided clear requirements, constructive feedback, and enough autonomy for independent design decisions. The office provided reliable hardware and stable connectivity, and a production facility visit in Week 4 directly improved the Zajil inventory schema design.

**Overall rating: Excellent** — real project ownership, genuine technical challenge, hardware integration experience, and a supportive team.

## Conclusion & Self-Assessment

The primary goal — practical software development experience in a real business context — was exceeded: two production systems, actively used by the company, were independently designed, built, and deployed. The Zajil Fiber Glass platform grew far beyond its initial scope, from a basic inventory tracker into a fully hardware-integrated business management platform.

**Gaps identified for future development:**
- The Jetson Nano + OAK-D AI inference pipeline (YOLOv8 e-waste detection) was deferred to the [Senior Design Project](https://github.com/faizanahmed3948) due to hardware procurement timelines.
- Both applications were built client-side on Firebase's JS SDK; a server-side backend (Node.js or Firebase Cloud Functions) would add stronger security and scalability — a concrete next step.

This training confirmed a career direction toward full-stack web development with cloud and hardware integration, and directly informed the design of the EBDDS senior design project (Jetson Nano + OAK-D AI e-waste detection).

## Full Report

The complete written report — with the full weekly log, tools/technologies tables, and reflections — is available here:

📄 [`Practical_Training_Report_Redacted.pdf`](./Practical_Training_Report_Redacted.pdf)

> **Note:** this version leaves out the supervisor-signed weekly hour-verification sheets, the handwritten-signature declaration page and the supervisor's email address, because they contain personal contact information. All technical content, figures and the completion certificate are unchanged.

## See more

[My portfolio](https://faizanahmed3948.github.io/my_portfolio/) has this work and my other projects.

## References

1. Google LLC, "Firebase Firestore Documentation." https://firebase.google.com/docs/firestore
2. Google LLC, "Firebase Authentication Documentation." https://firebase.google.com/docs/auth
3. EmailJS, "EmailJS Documentation." https://www.emailjs.com/docs/
4. NVIDIA Corporation, "Jetson Nano Developer Kit Getting Started Guide." https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit
5. Luxonis, "OAK-D Documentation." https://docs.luxonis.com/
6. Mozilla Developer Network, "Progressive Web Apps." https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps
7. Mozilla Developer Network, "Service Worker API." https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
8. J. Lindell, "JsBarcode," GitHub. https://github.com/lindell/JsBarcode
9. ZXing Team, "ZXing JavaScript Library," GitHub. https://github.com/zxing-js/library
10. Chart.js Contributors, "Chart.js Documentation." https://www.chartjs.org/docs/
11. Netlify Inc., "Netlify Documentation." https://docs.netlify.com/
12. Zebra Technologies, "ZP450 Thermal Label Printer User Guide." https://www.zebra.com/us/en/support-downloads/printers/desktop/zp450.html
13. davidshimjs, "qrcode.js — QR Code Generator," GitHub. https://github.com/davidshimjs/qrcodejs

---

<p align="center"><i>This repository documents the practical training experience and outcomes. Company source code (Certificate Management System and Zajil Fiber Glass platform) was handed over to Green Spring Recycling LLC and is not included here.</i></p>
