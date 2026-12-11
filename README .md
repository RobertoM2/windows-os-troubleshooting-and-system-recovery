# Windows OS Troubleshooting and System Recovery

**Author:** Roberto Morales Jr.  
**Date:** December 11, 2026  
**Environment:** Authorized simulated Windows training lab

## 🎯 Project Overview

I investigated abnormal application memory consumption on ADMIN, configured preventive recovery on HOMEPC, and restored Microsoft Edge launch functionality after a simulated incident. Tools: Task Manager, Resource Monitor, Event Viewer, System Protection and System Restore.

## 🛠️ Troubleshooting Methodology

Identify the problem; establish a theory; test the theory; plan the action; implement or escalate; verify functionality and preventive measures; document findings.

## 🔍 Task 1 — Diagnose Application Performance

### Step 1 — Running loggers

Observed process and file-change logging applications at sign-in.

![running loggers](screenshots/task-01-memory-leak/01-running-loggers.png)

### Step 2 — Task manager

Opened Task Manager and identified both logging applications.

![task manager](screenshots/task-01-memory-leak/02-task-manager.png)

### Step 3 — CPU performance

CPU utilization was 2% at this observation; no sustained CPU bottleneck was evident.

![cpu performance](screenshots/task-01-memory-leak/03-cpu-performance.png)

### Step 4 — Memory performance

Installed RAM was 2 GB, with 70% in use and 582 MB available.

![memory performance](screenshots/task-01-memory-leak/04-memory-performance.png)

### Step 5 — Resource monitor

Opened Resource Monitor to examine CPU, disk, network and memory.

![resource monitor](screenshots/task-01-memory-leak/05-resource-monitor.png)

### Step 6 — Initial commit

Observed processlogger.exe commit of 788,060 KB.

![initial commit](screenshots/task-01-memory-leak/06-initial-commit.png)

### Step 7 — Later commit

Sorted by Commit; processlogger.exe increased to 912,364 KB.

![later commit](screenshots/task-01-memory-leak/07-later-commit.png)

### Step 8 — Logger comparison

Selected both loggers; processlogger.exe reached 979,524 KB.

![logger comparison](screenshots/task-01-memory-leak/08-logger-comparison.png)

### Step 9 — Applications open

Opened Firefox and other applications; physical memory reached 85% and processlogger.exe commit reached 1,088,788 KB.

![applications open](screenshots/task-01-memory-leak/09-applications-open.png)

### Step 10 — Applications closed

After closing applications, processlogger.exe commit increased to 1,213,228 KB.

![applications closed](screenshots/task-01-memory-leak/10-applications-closed.png)

### Findings

| Observation | Commit (KB) |
|---|---:|
| Initial | 788,060 |
| Later | 912,364 |
| Before test | 979,524 |
| Apps open | 1,088,788 |
| Apps closed | 1,213,228 |

Committed memory increased by 425,168 KB (~415 MiB, 54%). The file change logger remained near 28,440–28,740 KB in later observations. This is consistent with a memory leak, not proof of defective RAM. Commit measures committed virtual memory, not physical RAM currently resident. Recommended action: obtain authorization to stop or update the faulty application and retest. Permanent remediation was not verified.

![Observed commit trend](diagrams/memory-commit.png)

## Configure System Protection

### Step 1 — Run command

Ran SystemPropertiesProtection.exe using Windows + R.

![run command](screenshots/task-02-system-protection/01-run-command.png)

### Step 2 — Protection disabled

Confirmed protection was initially off on C:.

![protection disabled](screenshots/task-02-system-protection/02-protection-disabled.png)

### Step 3 — Enable protection

Enabled protection on C: and set maximum usage to 5% (3.97 GB). Applied settings.

![enable protection](screenshots/task-02-system-protection/03-enable-protection.png)

### Step 4 — Create baseline

Clicked Create and entered baseline as the restore point name.

![create baseline](screenshots/task-02-system-protection/04-create-baseline.png)

### Step 5 — Creation success

Windows confirmed successful creation.

![creation success](screenshots/task-02-system-protection/05-creation-success.png)

### Step 6 — Event viewer

Opened Event Viewer > Windows Logs > Application.

![event viewer](screenshots/task-02-system-protection/06-event-viewer.png)

### Step 7 — Event 8194

Verified Event ID 8194, System Restore, with description baseline and successful creation.

![event 8194](screenshots/task-02-system-protection/07-event-8194.png)

### Outcome

System Protection was enabled and the baseline restore point was verified in the Application log. Restore points protect system files and settings; they are not a substitute for personal file backups.

## Recover from application launch failures

### Step 1 — Firefox error

Reproduced Firefox shortcut failure; declined to delete the shortcut.

![firefox error](screenshots/task-03-system-recovery/01-firefox-error.png)

### Step 2 — Shortcut properties

Inspected the target C:\Program Files\Mozilla Firefox\firefox.exe.

![shortcut properties](screenshots/task-03-system-recovery/02-shortcut-properties.png)

### Step 3 — Location error

Open File Location failed.

![location error](screenshots/task-03-system-recovery/03-location-error.png)

### Step 4 — Missing directory

File Explorer could not locate the expected Firefox installation directory.

![missing directory](screenshots/task-03-system-recovery/04-missing-directory.png)

### Step 5 — Edge error

Microsoft Edge also failed to launch, confirming multiple applications were affected.

![edge error](screenshots/task-03-system-recovery/05-edge-error.png)

### Step 6 — Restore command

Ran rstrui.exe using Windows + R.

![restore command](screenshots/task-03-system-recovery/06-restore-command.png)

### Step 7 — Restore wizard

Opened the System Restore wizard and selected Next.

![restore wizard](screenshots/task-03-system-recovery/07-restore-wizard.png)

### Step 8 — Select baseline

Selected the manual baseline restore point dated December 11, 2026, 9:04:12 AM.

![select baseline](screenshots/task-03-system-recovery/08-select-baseline.png)

### Step 9 — Confirm restore

Confirmed the restore point and C: system volume.

![confirm restore](screenshots/task-03-system-recovery/09-confirm-restore.png)

### Step 10 — Restore warning

Reviewed the warning and confirmed the restoration.

![restore warning](screenshots/task-03-system-recovery/10-restore-warning.png)

### Step 11 — Restore preparation

Allowed Windows to prepare restoration without interruption.

![restore preparation](screenshots/task-03-system-recovery/11-restore-preparation.png)

### Step 12 — Restore progress

Waited for system files and settings to be restored.

![restore progress](screenshots/task-03-system-recovery/12-restore-progress.png)

### Step 13 — Restore success

Signed in again as Sam; Windows confirmed successful restoration and reported documents unaffected.

![restore success](screenshots/task-03-system-recovery/13-restore-success.png)

### Step 14 — Edge verification

Launched Microsoft Edge successfully; the blank page confirms launch, not internet connectivity.

![edge verification](screenshots/task-03-system-recovery/14-edge-verification.png)

### Step 15 — Firefox residual

Firefox still reported Could not load XPCOM; documented the outstanding issue.

![firefox residual](screenshots/task-03-system-recovery/15-firefox-residual.png)

### Outcome

System Restore completed successfully and Edge launched. Firefox remained affected; the lab explicitly allowed this limitation. The exact cause of missing application files was not established. Although titled Resolve Boot Issue, Windows was accessible before recovery. Formal grading was not provided.

![Recovery workflow](diagrams/recovery-workflow.png)

## 💻 Commands and Tools

| Command | Purpose |
|---|---|
| taskmgr.exe | Task Manager |
| resmon.exe | Resource Monitor |
| SystemPropertiesProtection.exe | System Protection |
| eventvwr.msc | Event Viewer |
| rstrui.exe | System Restore |

## 📚 Lessons Learned

Monitor commit over time, compare processes under controlled workloads, create recovery points before approved changes, verify events and test applications after recovery. Document residual failures instead of declaring full resolution.

## 📋 Evidence and Scope

Screenshots are actual lab evidence; diagrams are original explanatory illustrations. Lab instruction screens containing credentials were excluded. Review screenshots and training-provider sharing permissions before publishing.
