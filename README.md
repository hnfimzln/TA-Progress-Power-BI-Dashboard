# Turnaround (TA) Progress Analytics Dashboard | Power BI

Interactive Power BI dashboard built to track planning, preparation, and execution progress of multiple industrial Turnarounds (TAs) across several operating regions — consolidating scattered weekly reporting into one governed, centralized view for stakeholders.

> **Note on data:** This project was built during my Data Analyst placement at PETRONAS Carigali. To respect data confidentiality, all region names, campaign names, dates, and figures shown here are **fictionalized/generic** and do not reflect real operational data. The write-up below focuses on the data architecture, modeling logic, and analytical approach rather than any proprietary business content.

---

## 🎯 Problem

Turnaround progress data was being reported in inconsistent formats — different regions used different weekly check-in templates (Excel for some, Word for others), and a brand-new file was created every single week. This made it impossible to build a reliable, automated reporting layer directly on top of the raw check-ins.

## 🛠️ Solution

I designed a two-layer data pipeline to solve this:

1. **Consolidation layer (Excel):** A centralized planning & preparation tracker that pulls in updates from all regional schedulers into one consistent structure, regardless of the source format.
2. **Reporting layer (Excel → Power BI):** A dedicated progress-tracking file that layers in milestone data (governance dates, actual dates, remarks) on top of the consolidated planning data, which then feeds the Power BI model directly.

This separation meant regional teams could keep using whatever check-in format worked for them operationally, while reporting stayed clean, consistent, and automation-friendly.

## 📊 Dashboard Features

- **Overall View** — Traffic-light status indicators (Green / Yellow / Red / White) summarizing milestone health across all active turnarounds at a glance
- **Regional Views** — Turnaround progress, milestone dates, and activity status broken out per region
- **Analysis View** — Summary charts comparing progress and performance across turnarounds

## ⚙️ Key Technical Work

- **Dynamic DAX measures** for cost/progress tracking (plan vs. actual, YTD, variance) that automatically recalculate as new monthly data is appended to the source files — no manual re-modeling needed each reporting cycle
- **Custom date-bridge table** built in Power Query to resolve mismatched month formats (e.g. abbreviated vs. full month names) across multiple source tables — a common but under-documented data-modeling problem when consolidating from manually-maintained Excel files
- **Debugged a duplicate data-label rendering issue** on a combo (line + clustered column) variance chart, caused by conflicting dual data series
- **Milestone tracking logic** combining governance-approved dates, weekly check-in updates, and planner data into a single source of truth

## 🧰 Tech Stack

`Power BI` · `DAX` · `Power Query (M)` · `Excel`

## 📸 Preview

> **Note:** This dashboard is a fictionalized recreation for portfolio and demonstration purposes. Project names, dates, statuses, and other figures have been replaced with fictional data.

### 📊 Dashboard Overview

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a5ac982-8138-47bd-8dc4-d710adb10ee6" alt="Turnaround Progress Dashboard - Overview" width="95%">
</p>

### 🌍 Regional Progress

<p align="center">
  <img src="https://github.com/user-attachments/assets/b9a91c5f-68ec-4b5d-9df1-0051127d9313" alt="Turnaround Progress Dashboard - Regional View" width="95%">
</p>

### 📈 Analysis & Performance

<p align="center">
  <img src="https://github.com/user-attachments/assets/e0be2b8a-4fb7-4dd6-9d54-136109f1d633" alt="Turnaround Progress Dashboard - Analysis View" width="80%">
</p>

---

### About this project
Built as part of my Data Analyst placement (Protégé-GEES program) working in Turnaround Planning. This repo documents the technical approach and is a reference for the analytical/engineering thinking behind the dashboard, not a reproduction of the live tool.
