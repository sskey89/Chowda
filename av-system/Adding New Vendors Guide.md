# Adding New Vendors to the AV System Assistant

This guide walks you through every step needed when adding a new vendor to the Copilot troubleshooting framework. Follow it exactly so nothing breaks.

---

## Before You Start

You will need:

- [ ] The vendor's documentation (offline help folder, PDFs, or web docs)
- [ ] Access to the Assistants project folder on your PC
- [ ] Access to the SharePoint document library
- [ ] (Optional) A GitHub account to push the vendor repo

## Step-by-Step Checklist

### 1. Build the Vendor Assistant

Use Claude Code in the Assistants project folder and say:

> "Build an assistant for [Vendor Name] located at [path to documentation]"

Claude will follow the vendor-assistant-builder playbook automatically. This creates:

- `.github/skills/` — Topic-based skills with .md reference articles
- `.github/copilot-instructions.md` — GitHub Copilot entry point
- `sharepoint/` — SharePoint-ready folder
- Searchable HTML and MD indexes

**Verify before moving on:**
- [ ] Skills folder has reference .md files in each topic
- [ ] Each SKILL.md has a description with "Use when" triggers
- [ ] copilot-instructions.md lists all skills
- [ ] sharepoint/ folder has instructions .md, indexes, and references/

---

### 2. Add the Prompt Builder Template

Open `Prompt Generator/Prompt_Builder_v1.html` in Claude Code and ask:

> "Add a troubleshooting template for [Vendor Name] [Model]"

This adds a default template to the Prompt Builder with:
- Fields mapped to incident details (issue, hardware, environment, SharePoint URL)
- Vendor-specific instructions and rules
- Source citation format matching the vendor's documentation

**Verify:**
- [ ] New template appears in the Prompt Builder when you open it
- [ ] Fields make sense for that vendor's products
- [ ] Source field mentions SharePoint

---

### 3. Copy to the SharePoint-Upload Folder

Create a new folder in `SharePoint-Upload/` named after the vendor:

```
SharePoint-Upload/
  AV-System/           ← already exists
  Q-SYS/               ← already exists
  Netgear-GS510TPP/    ← already exists
  [New-Vendor]/        ← CREATE THIS
```

Copy the contents of the new assistant's `sharepoint/` folder into it:

```
[New-Vendor]/
  [Vendor] Assistant Instructions.md
  [Vendor]_Index.md
  [Vendor]_Index.html
  references/
  originals/ (or Content/)
```

---

### 4. Update the AV System Instructions

Open `SharePoint-Upload/AV-System/AV System Assistant Instructions.md` and update:

**A. Add to the Registered Vendor Libraries table:**

```markdown
| **[Vendor Name]** | [Vendor] Assistant | [X] articles — [brief description of products] |
```

**B. Add cross-vendor boundary checks** to the boundary table if the new vendor's devices interact with existing vendors. Common boundaries:

| If the new vendor makes... | Add boundary checks for... |
|---------------------------|---------------------------|
| Network switches | IGMP, QoS/DSCP, PTP, PoE budget, VLAN tagging, STP |
| DSP/audio processors | Dante/AES67 clocking, multicast, gain structure, AEC |
| Video endpoints | HDMI/HDCP, video multicast bandwidth, IGMP |
| Control processors | IP connectivity, port conflicts, VLAN routing |
| Microphones/speakers | Dante channel routing, PoE power draw, firmware |
| Conferencing codecs | SIP registration, firewall ports, QoS for voice |
| Cameras | RTSP streams, PoE power, IGMP for multicast video |

**C. Add to Common Multi-Vendor Issues** if the new vendor introduces new failure patterns.

---

### 5. Update the Vendor Library Index

Open `SharePoint-Upload/AV-System/Vendor Library Index.md` and:

**A. Add a new section** under "Registered Libraries":

```markdown
### [Vendor Name] [Model]
- **Products covered:** [list models]
- **Articles:** [X] reference articles
- **Topics:** [list topic areas]
- **Default IP:** [if applicable]
- **Default credentials:** [if applicable]
- **Documentation version:** [date/version]
```

**B. Add a cross-vendor reference table** if the vendor's devices commonly pair with an existing vendor. Example format:

```markdown
### When [Vendor A] + [Vendor B] are in the same system:

| [Vendor A] Setting | [Vendor B] Setting That Must Match |
|--------------------|------------------------------------|
| [Setting 1]        | [Corresponding setting]            |
```

---

### 6. Upload to SharePoint

Upload ONLY the changed/new folders to SharePoint:

1. Upload the new `[New-Vendor]/` folder to the SharePoint document library
2. Replace the updated `AV-System/AV System Assistant Instructions.md`
3. Replace the updated `AV-System/Vendor Library Index.md`

**Do NOT re-upload unchanged vendor folders** (Q-SYS, Netgear) unless you've updated their content.

Wait for SharePoint to index the new files (can take a few minutes to a few hours depending on your tenant).

---

### 7. Push to GitHub (Optional)

If you want the vendor assistant in a GitHub repo:

```
cd [vendor-assistant-folder]
git init
git remote add origin https://github.com/[your-org]/[repo-name].git
git add .
git commit -m "Initial commit: [Vendor] Copilot troubleshooting assistant"
git branch -M main
git push -u origin main
```

---

### 8. Update the CLAUDE.md

Open `Assistants/CLAUDE.md` and add the new vendor:

```markdown
## [Vendor Name] Assistant

`[folder-path]/`

GitHub: https://github.com/[org]/[repo]
```

Update the folder structure diagram at the bottom.

---

### 9. Test

Test the new vendor in three ways:

**A. Single-vendor test:**
1. Open the Prompt Builder
2. Select the new vendor's troubleshooting template
3. Enter a test issue, generate the prompt
4. Paste into Copilot — verify it finds answers and cites sources

**B. Multi-vendor test:**
1. Select the "AV System Troubleshooting (Multi-Vendor)" template
2. List devices from the new vendor AND an existing vendor in the system inventory
3. Enter an issue that spans both vendors
4. Paste into Copilot — verify it searches both libraries and checks cross-vendor boundaries

**C. Verify citations:**
- Click a cited source link — does it open the correct article in SharePoint?
- Is the vendor name correct in each citation?

---

## Quick Reference: Files You Touch When Adding a Vendor

| File | Action |
|------|--------|
| `vendor-assistant-builder/SKILL.md` | READ — follow the playbook |
| `Prompt Generator/Prompt_Builder_v1.html` | EDIT — add troubleshooting template |
| `SharePoint-Upload/[New-Vendor]/` | CREATE — copy from assistant's sharepoint/ |
| `SharePoint-Upload/AV-System/AV System Assistant Instructions.md` | EDIT — add vendor to table, add boundaries |
| `SharePoint-Upload/AV-System/Vendor Library Index.md` | EDIT — add vendor details, cross-vendor refs |
| `Assistants/CLAUDE.md` | EDIT — add vendor to project map |

## What NOT to Change

- **Do not rename existing vendor folders** in SharePoint — Copilot has them indexed
- **Do not delete the AV-System folder** — it's the multi-vendor entry point
- **Do not modify other vendors' Assistant Instructions** unless updating cross-vendor content
- **Do not change the references/ prefix format** (`vendor-topic--filename.md`) — Copilot searches by prefix
