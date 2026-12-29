# 🚀 Rocket Classroom Builder
## Quick Start Guide — Version 1.1.2

**Create and synchronize Google Classrooms in three easy steps!**

Rocket Classroom Builder is a free tool that helps schools create Google Classrooms, assign teachers, and synchronize students using roster CSV files.

Available for **macOS and Windows**.

---

## Before You Begin

You'll need:

- A Google Workspace for Education environment.
- GAM (Google Apps Manager) installed and authorized for your organization.
- Appropriate Google Workspace administrator permissions.
- Four roster CSV files: **Teachers, Students, Sections, and Enrollments**.

**New to GAM?** Follow the [GAMADV-XTD3 setup instructions](https://github.com/taers232c/GAMADV-XTD3/wiki) before using Rocket Classroom Builder.

Each school or district must use its own GAM configuration and Google Workspace credentials.

## Step 1 — Choose Your Files

1. Open Rocket Classroom Builder.
2. Verify that the top of the screen shows **GAM Ready**.
3. Click **Choose Folder**.
4. Select the folder containing your four roster CSV files.

Your folder should contain:

```text
Teachers.csv
Students.csv
Sections.csv
Enrollments.csv
```

Rocket Classroom Builder uses these files to identify courses, teachers, and students.

**Tip:** Keep your CSV filenames consistent and replace the roster files with updated exports before synchronization.

## Step 2 — Choose Your Terms

Select which academic terms you want to synchronize.

| Term | Meaning |
|---|---|
| All Year (AY) | Full-year classes |
| Semester 1 (1) | First-semester classes |
| Semester 2 (2) | Second-semester classes |

You can enable any combination of terms.

### Optional: Set Sync Dates

Each term has optional **Start** and **End** date fields.

For example:

| Term | Start | End |
|---|---|---|
| All Year | August 1 | June 15 |
| Semester 1 | August 1 | January 15 |
| Semester 2 | January 16 | June 15 |

These are example dates; use your school's actual calendar.

**Leave dates blank to sync an enabled term anytime.**

Disabled terms or terms outside their scheduled date ranges are skipped. Their existing Google Classrooms are not automatically archived or deleted.

## Step 3 — Start Syncing

Choose how you'd like Rocket Classroom Builder to run.

### Run Now

Click **Run Now** to begin synchronizing immediately.

Rocket will display:

- A live progress bar and completion percentage.
- The Classroom currently being processed.
- Counts of created and updated courses.
- Any issues encountered.
- Elapsed time and estimated time remaining.

When the import finishes, review the results.

### Automate

Click **Automate** to configure daily synchronization.

1. Enable **Run automatically each day**.
2. Choose your preferred run time.
3. Click **Save My Settings**.

Rocket will use your saved roster folder, selected terms, and date ranges for future automatic imports.

**Important:** Rocket Classroom Builder must remain running for scheduled imports to occur. The computer must also remain awake and connected to the internet.

## Understanding Import Results

After synchronization, Rocket reports the number of courses created or updated, teacher and student enrollments, and any issues.

A few failed courses do not necessarily mean the entire import failed. For example, a teacher account outside your Google Workspace domain may be ineligible to own a Classroom.

Review reported issues and correct roster or account problems when appropriate.

## macOS Users: Folder Permissions

macOS may require permission before Rocket can access your roster folder.

Before relying on automatic imports:

1. Select your roster folder.
2. Click **Run Now**.
3. Approve any folder-access prompts from macOS.
4. Confirm the import can read your CSV files.

If your roster folder changes, you may need to grant access again.

## Troubleshooting

| Problem | What to Check |
|---|---|
| GAM not found | Verify GAM is installed and choose its executable location. |
| Classroom creation fails | Confirm the teacher account exists and has the required Google Classroom permissions. |
| Classes are missing | Check selected terms, date ranges, and roster data. |
| Automatic import didn't run | Confirm automation is enabled, Rocket is open, and the computer is awake. |
| Sync takes a long time | Large rosters and GAM/Google API response times can increase processing time. |
| Some classes are skipped | Review the import results for validation or account errors. |

## Important Safety Information

Rocket Classroom Builder modifies Google Classroom data using your organization's GAM authorization.

Before your first production import, review your roster files, confirm your selected terms, and perform a small test when possible.

Keep your GAM credentials secure. Never share them with other organizations.

Rocket Classroom Builder is provided free of charge **“AS IS,” without warranties of any kind**, to the maximum extent permitted by law. The developers and distributors disclaim liability for data loss, unintended changes, or other damages arising from its use, to the extent permitted by applicable law.
