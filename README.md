# 🚀 Rocket Classroom Builder
**Version 1.1.2 — Smarter Scheduling. Simpler Classroom Management.**

Rocket Classroom Builder is a free desktop application that helps schools create and synchronize Google Classroom courses using CSV roster files and GAM.

Designed with simplicity in mind, Rocket Classroom Builder makes it easier to manage hundreds of Google Classrooms without manually creating courses or enrolling students.

Available for **macOS and Windows**.

## ✨ Features

### Simple, Modern Interface
- Clean dark-mode design with large buttons and easy-to-follow steps.
- Three-step workflow: **Choose Files → Choose Terms → Start Syncing**.
- Technical details available when needed without cluttering the main screen.

### Automatic Classroom Creation
- Create Google Classrooms from your existing roster data.
- Assign teachers and enroll students.
- Reuse existing Rocket-managed courses to help prevent duplicates.
- Automatically activate newly created Classrooms.

### Flexible Term Scheduling
Choose which academic terms to synchronize:

- **AY** — All Year
- **1** — First Semester
- **2** — Second Semester

Each term can be enabled or disabled independently.

Optional start and end dates allow schools to configure their academic-year synchronization schedule in advance.

Disabled terms and terms outside their configured dates are skipped without modifying their existing Classrooms.

### Automatic and Manual Synchronization
- **Run Now:** Synchronize your roster immediately.
- **Automate:** Schedule daily synchronization at a selected time.
- **Manual CSV Import:** Select and review roster files before importing.

Automatic synchronization requires Rocket Classroom Builder to remain running.

### Live Synchronization Progress
Follow automatic imports as they happen:

- Live progress bar and completed Classroom count.
- Current Classroom being processed.
- Created, updated, and issue counts.
- Elapsed time and estimated time remaining.
- Final synchronization summary.

Time estimates may vary depending on GAM and Google Workspace response times.

## 📋 Requirements

- macOS (Apple Silicon) or 64-bit Windows
- Google Workspace for Education
- GAM/GAMADV-XTD3 installed and authorized for your organization
- Google Workspace administrator permissions appropriate for Classroom management
- Four CSV roster files: Teachers, Students, Sections, and Enrollments

Each organization must configure GAM with its own Google Workspace credentials.

## 🚀 Quick Start

### 1. Install and Configure GAM

Install and authorize GAM before opening Rocket Classroom Builder.

GAM must be able to access your organization's Google Workspace environment.

For setup instructions, visit the [GAMADV-XTD3 documentation](https://github.com/taers232c/GAMADV-XTD3/wiki).

### 2. Install Rocket Classroom Builder

**macOS:** Open the downloaded `.dmg` and move Rocket Classroom Builder to Applications.

**Windows:** Run the downloaded `.exe` installer.

Launch Rocket Classroom Builder. The application will check for GAM and allow you to specify its location if necessary.

### 3. Choose Your Files

Place the four CSV files in one folder:

Teachers.csv
Students.csv
Sections.csv
Enrollments.csv


Select that folder in Rocket Classroom Builder.

The CSV files must follow the supported roster structure. Files exported from compatible SIS or roster-management systems may be used.

### 4. Choose Your Terms

Select the terms you want synchronized.

For example:

**First Semester**
- All Year: Enabled
- Semester 1: Enabled
- Semester 2: Disabled

**Second Semester**
- All Year: Enabled
- Semester 1: Disabled
- Semester 2: Enabled

You may optionally enter start and end dates for each term.

Leave dates blank to allow synchronization whenever that term is enabled.

### 5. Start Syncing

Choose **Run Now** to start immediately, or **Automate** to configure daily imports.

Rocket Classroom Builder will display synchronization progress and report any issues encountered.

## 🔒 Important Safeguards

Rocket Classroom Builder is designed to help protect existing Classroom data.

- Uses section-based tracking aliases to identify Rocket-managed courses.
- Avoids recreating existing courses when their tracking aliases are available.
- Skips disabled and out-of-schedule academic terms.
- Reports failed Classroom operations.
- Skips invalid roster entries during automatic synchronization while allowing valid entries to continue.
- Does not automatically archive or delete Classrooms merely because their term is disabled.

**Important:** Administrators should test roster files and settings before enabling unattended synchronization.

## 🍎 macOS Folder Access

On macOS, folder permissions may prevent scheduled imports from reading roster files until access has been granted.

Before enabling automatic synchronization, select your roster folder and run one successful import using **Run Now**.

Approve any macOS folder-access prompts that appear.

## ⚠️ Troubleshooting

**GAM not found:** Verify GAM is installed and select the correct GAM executable.

**GAM authorization errors:** Complete GAM authorization for your own Google Workspace domain.

**Classroom creation fails:** Confirm the assigned teacher exists and is eligible to own courses in your Google Workspace environment.

**Automatic import doesn't run:** Confirm automatic imports are enabled, Rocket remains open, and the scheduled time and roster folder are configured.

**Some classes are skipped:** Check term selections, date ranges, and roster validation results.

**Synchronization is slow:** GAM and Google Workspace processing times can vary depending on the number of courses and enrollments.

## 📦 Release Information

**Version:** 1.1.2

**Platforms:** macOS (Apple Silicon) and Windows (64-bit)

**License/Cost:** Free support utility. See the distribution's license and disclaimer files for applicable terms.

## ⚖️ Disclaimer

Rocket Classroom Builder is provided free of charge as a support tool for educational institutions and Google Workspace administrators.

**THE SOFTWARE IS PROVIDED “AS IS,” WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW.**

The developers and distributors disclaim liability, to the extent permitted by law, for data loss, unintended modifications, service interruptions, operational failures, or other damages arising from use of the software.

Users are responsible for verifying their roster data, maintaining appropriate backups, securing GAM credentials, and confirming that synchronization settings are appropriate for their organization.

Use of this software is at the user's own risk.

---

**Rocket Classroom Builder**

*Making Google Classroom management simpler, one school at a time.* 

Created by **David McManis**
