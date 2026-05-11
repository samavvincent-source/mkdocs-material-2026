# MkDocs Command Not Recognized

## Problem

After installing MkDocs Material, the following error occurred while trying to execute the `mkdocs` command:

```powershell
mkdocs : The term 'mkdocs' is not recognized
```

---

## Root Cause

The Python Scripts directory was not added to the Windows PATH environment variable.

As a result, PowerShell could not locate the MkDocs executable.

---

## Solution

Instead of relying on PATH configuration, MkDocs was executed using Python directly.

```powershell
python -m mkdocs serve
```

This method works reliably inside Python virtual environments and avoids PATH-related issues.

---



This troubleshooting process provided practical understanding of:

- Python virtual environments
- PowerShell execution policies
- Windows development environment behavior
- PATH configuration issues
- Local development servers
- Live reload workflows
- Documentation project structure

The experience also reinforced the importance of understanding development tooling behavior instead of relying solely on default configurations.