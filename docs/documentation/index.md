---
title: Documentation
---

# Documentation Overview

Welcome to the documentation section! Here you'll find notes, guides, and reference materials organized by topic.

<hr class="section-divider">

## Available Documents

<div class="card-grid" markdown>

<div class="doc-card" style="background-image: url('https://drive.google.com/thumbnail?id=11JF64u4UmLNtrHdB5WT41i1pH4-UBSXz&sz=w800');" markdown>

### Expectations

A clear expectations and access plan draft for all user and core team member.

[:octicons-arrow-right-24: Read More](expectation.md)

</div>

<div class="doc-card" style="background-image: url('20261215_095937.jpg');" markdown>

### RFIDCounter

Setup, testing, and hardware wiring documentation for the RFID Counter project.

[:octicons-arrow-right-24: Read More](RFIDCounter.md)

</div>

</div>

<hr class="section-divider">

## How to Add New Documents

### Adding a New Page

1. Create a new `.md` file in the `docs/documentation/` folder (e.g., `my-new-topic.md`).
2. Copy the content from `template.md` as a starting point.
3. Add your new page to `mkdocs.yml` under the `Documentation` section:

```yaml
nav:
  - Documentation:
    - Overview: documentation/index.md
    - Getting Started Guide: documentation/getting-started.md
    - Blank Template: documentation/template.md
    - My New Topic: documentation/my-new-topic.md  # <- add here

### RFIDCounter

Mostly used software in Fab Lab

[:octicons-arrow-right-24: Read Guide](installation.md)

<div class="doc-card" style="background-image: url('https://drive.google.com/thumbnail?id=1Lj5d11XVvTUJN1gPjvFBOS0ZFoCAJX6v&sz=w800');" markdown>
</div>

###  Blank Template

Copy this template to create new documentation pages quickly.

[:octicons-arrow-right-24: View Template](template.md)

</div>

</div>

---

## ➕ How to Add New Documents

!!! info "Adding a New Page"

    1. **Create** a new `.md` file in the `docs/documentation/` folder  
       _(e.g., `my-new-topic.md`)_

    2. **Copy** the content from `template.md` as a starting point

    3. **Add** your new page to `mkdocs.yml` under the `Documentation` section:

        ```yaml
        nav:
          - Documentation:
              - Overview: documentation/index.md
              - Getting Started Guide: documentation/getting-started.md
              - "📝 Blank Template": documentation/template.md
              - My New Topic: documentation/my-new-topic.md    # ← add here
        ```

    4. **Save** and run `mkdocs serve` to see your changes!
