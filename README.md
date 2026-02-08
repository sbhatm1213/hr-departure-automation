### hr-departure-automation
### HR Operations
### HRSC Departure Automation

### Overview

Python automation to streamline employee departure processing by generating experience letters and submitting departure service requests through the internal HR portal.

Built to reduce manual HR effort and ensure consistent documentation.

---

### What it does

* Reads employee departure data from Excel
* Generates Experience Letters:

  * FTE and Intern templates (Mail Merge)
* Saves letters as individual DOCX files
* Uses Selenium to:

  * Open internal HR portal
  * Search and create **India – Depart** service requests
  * Auto-fill employee details and departure date
  * Submit requests automatically

---

### Tech Stack

Python, Selenium, pandas, xlwings, MailMerge

---

### How to run

1. Update network paths and ChromeDriver location in the script
2. Ensure Excel input file and Word templates are available
3. Run:

```bash
python script.py
```

---

### Notes

* Designed for internal enterprise HR system
* Requires portal access and shared drive permissions
* UI element selectors may need updates if the portal changes

---

**Year:** ~2018–2020
Reference project demonstrating real-world HR process automation.
