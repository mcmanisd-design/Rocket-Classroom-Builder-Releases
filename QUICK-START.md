# Rocket Classroom Builder
## Quick Start Guide — v1.1.2

Create and synchronize Google Classrooms in three easy steps.

### Before You Begin

You'll need:

- Google Workspace for Education with appropriate administrator permissions.
- GAM/GAMADV-XTD3 installed and authorized.
- Four CSV files: Teachers, Students, Sections, and Enrollments.

Each organization must configure GAM using its own Google Workspace credentials.

## Step 1 — Choose Your Files

Place your four CSV files together in one folder. Rocket uses them to match teachers, students, and classes.

### Required CSV Headers

The following are the minimum headers needed by Rocket Classroom Builder. Use these exact names.

**1. Teachers.csv**

```csv
Teacher_id,Teacher_email
```

- `Teacher_id` — Unique identifier for the teacher.
- `Teacher_email` — Teacher's Google Workspace email address.

**2. Students.csv**

```csv
Student_id,Student_email
```

- `Student_id` — Unique identifier for the student.
- `Student_email` — Student's Google Workspace email address.

**3. Sections.csv**

```csv
Section_id,Teacher_id,Course_name,Period,Term_name
```

- `Section_id` — Unique identifier for each section. Keep this stable between imports to prevent duplicate Classrooms.
- `Teacher_id` — Must match a teacher in Teachers.csv.
- `Course_name` — Name of the course.
- `Period` — Class period.
- `Term_name` — Academic term: `AY`, `1`, or `2`.

Additional teacher columns are supported:

```csv
Teacher_2_id,Teacher_3_id,Teacher_4_id
```

These allow multiple teachers to be associated with a section.

**4. Enrollments.csv**

```csv
Section_id,Student_id
```

- `Section_id` — Must match a section in Sections.csv.
- `Student_id` — Must match a student in Students.csv.

Each enrollment is a separate row.

### Important CSV Rules

- Save files in CSV format, with the first row containing column headers.
- Teacher and student IDs must match their corresponding IDs in Sections.csv and Enrollments.csv.
- Use valid Google Workspace email addresses.
- Do not change existing Section IDs between imports unless the section genuinely changes.
- Additional columns from Clever or your SIS are fine. Rocket uses the fields it needs.
- Keep the four CSV files together in the selected roster folder.

**Tip:** Clever-compatible exports already include these headers. If you're creating CSV files manually, you only need the required fields shown above.

## Step 2 — Choose Your Terms

Select which classes Rocket should synchronize.

| Term | Meaning |
|---|---|
| AY | All Year |
| 1 | First Semester |
| 2 | Second Semester |

Enable any combination of terms.

### Optional Scheduling Dates

Each term has optional Start and End dates. Leave them blank to synchronize an enabled term anytime.

For example, you can schedule AY and Semester 1 during the fall, followed by AY and Semester 2 during the spring.

Disabled or out-of-schedule terms are skipped without automatically archiving or deleting existing Classrooms.

## Step 3 — Start Syncing

**Run Now:** Start synchronization immediately using your selected roster folder and term settings.

**Automate:** Enable daily automatic synchronization, choose a run time, and save your settings.

Rocket Classroom Builder must remain open, and the computer must stay awake and connected to the internet for scheduled imports.

### Live Progress Monitor

During automatic synchronization, Rocket displays:

- Completed Classrooms and overall progress.
- Current Classroom being processed.
- Courses created and updated.
- Issues encountered.
- Elapsed time and estimated time remaining.

When finished, review the synchronization summary.

## macOS Folder Permissions

Before relying on scheduled imports, use Run Now once and approve any macOS folder-access requests. This allows Rocket to access the roster folder during future runs.

## Troubleshooting

| Problem | What to Check |
|---|---|
| GAM not found | Select the correct GAM executable. |
| Missing teachers | Check Teacher IDs and email addresses. |
| Missing students | Check Student IDs and enrollment relationships. |
| Classes not syncing | Check selected terms and date ranges. |
| Duplicate classes | Verify Section IDs remain consistent. |
| Automatic import not running | Keep Rocket open and the computer awake. |
| Classroom creation errors | Check Google Workspace account permissions and import results. |

## Important Safety Information

Rocket Classroom Builder modifies Google Classroom data using your organization's GAM authorization.

Test your roster files before enabling unattended synchronization. Keep GAM credentials secure and maintain appropriate backups.

Rocket Classroom Builder is provided free of charge **“AS IS,” without warranties of any kind**, to the maximum extent permitted by applicable law. The developers and distributors disclaim liability for data loss, unintended changes, service interruptions, or other damages arising from use of the software, to the extent permitted by law.

---
