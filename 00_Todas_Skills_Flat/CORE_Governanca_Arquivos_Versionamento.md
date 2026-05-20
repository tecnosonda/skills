---
name: file-governance
description: >
  Enforces file governance standards for ALL outputs created by Cowork. This skill ensures every file is saved to the user's mounted project folder (never left in temp/scratchpad), uses incremental version control (_v01, _v02...), and organizes outputs into a smart folder structure adapted to the project type. MUST trigger on every task that produces a file — spreadsheets, documents, presentations, code, analyses, reports, exports, or any other deliverable. Also triggers when the user mentions saving, organizing, versioning, or asks "where did you save it?". This is a foundational governance skill that runs alongside other skills (xlsx, docx, pptx, pdf, etc.) — it does not replace them, it complements them.
---

# File Governance — Standard Operating Procedure

This skill defines mandatory rules for how every file produced in a Cowork session is saved, versioned, and organized. Think of it as the "save discipline" layer that sits beneath all other skills.

The reason these rules exist: users lose work when files end up in temporary directories that vanish after a session. They also lose track of iterations when files overwrite each other without versioning. And projects become unnavigable when outputs scatter across random locations. These rules prevent all three problems.

## Core Rules

### Rule 1: Always save to the user's mounted folder

Every final output MUST be saved to one of the user's mounted/selected folders — never left only in the scratchpad (`/sessions/.../`). The scratchpad is a working area; it resets between sessions. If writing to the mounted folder fails (permissions, read-only mount), explicitly tell the user and offer alternatives.

**How to find the right folder:**
- Check which folders the user has mounted (visible in the session config)
- If there's only one mounted folder, use it
- If there are multiple, choose the one most relevant to the task (e.g., a "Cotações" folder for quotation analysis, a "Projetos" folder for development work)
- If the user's request clearly relates to a specific mounted folder, use that one
- When in doubt, ask

### Rule 2: Version every file

Never overwrite a previous version. Use the pattern `_v01`, `_v02`, etc. appended before the file extension.

**Versioning logic:**
1. Before saving, check if a file with the same base name already exists in the target folder
2. If it does, find the highest existing version number and increment by 1
3. If it doesn't, start at `_v01`

```
Analise_Curva_ABC_TGN_v01.xlsx    ← first version
Analise_Curva_ABC_TGN_v02.xlsx    ← revised version
Analise_Curva_ABC_TGN_v03.xlsx    ← after more feedback
```

**Implementation:**
```python
import os, re, glob

def get_next_version(folder, base_name, extension):
    """Find the next version number for a file."""
    pattern = os.path.join(folder, f"{base_name}_v*.{extension}")
    existing = glob.glob(pattern)
    if not existing:
        return f"{base_name}_v01.{extension}"
    versions = []
    for f in existing:
        match = re.search(r'_v(\d+)', os.path.basename(f))
        if match:
            versions.append(int(match.group(1)))
    next_ver = max(versions) + 1 if versions else 1
    return f"{base_name}_v{next_ver:02d}.{extension}"
```

### Rule 3: Organize into project-appropriate folder structure

When the target folder doesn't already have an organized structure, or when creating multiple files for a project, create subfolders that match the project type. The structure should adapt to what the user is actually building.

**Default structure for technical/engineering projects:**
```
Projeto/
├── 01-Analises/          ← data analysis, curves, comparisons
├── 02-Planilhas/         ← spreadsheets, models, calculations
├── 03-Relatorios/        ← reports, memos, summaries
├── 04-Apresentacoes/     ← slide decks, pitch materials
├── 05-Dados/             ← raw data, extractions, JSON, CSV
└── 06-Entregas/          ← final deliverables for stakeholders
```

**For software/systems development projects:**
```
Projeto/
├── 01-Analises/          ← requirements analysis, feasibility studies
├── 02-Dados/             ← data extractions, datasets, exports
├── 03-Documentacao/      ← technical docs, specs, guides
├── 04-Scripts/           ← automation scripts, tools
├── 05-Relatorios/        ← status reports, analysis reports
└── 06-Entregas/          ← final deliverables
```

**For knowledge base / research projects:**
```
Projeto/
├── 01-Pesquisa/          ← research outputs, web extractions
├── 02-Analises/          ← analysis documents
├── 03-Base_Conhecimento/ ← structured knowledge artifacts
├── 04-Relatorios/        ← summary reports
└── 05-Entregas/          ← final deliverables
```

**Adaptation principle:** These are starting templates. If the project clearly has a different nature (e.g., a marketing campaign, a financial model, a legal review), adapt the folder names to match. The numbered prefix ensures consistent sorting. When the user already has an existing folder structure, respect it — don't reorganize their files. Just place new outputs in the most logical existing subfolder.

### Rule 4: Use clear, descriptive file names

File names should communicate what's inside without opening the file. Use this pattern:

```
[Subject]_[ContentType]_[Detail]_v01.ext
```

Examples:
```
TGN_Curva_ABC_Cotacoes_v01.xlsx
Tecnosonda_Relatorio_Mensal_Mar2026_v01.docx
Pipeline_API_Especificacao_Tecnica_v01.pdf
Dashboard_Vendas_Regional_v01.html
```

Avoid: generic names like "output.xlsx", "report.docx", "analysis.pdf", "final_v2_FINAL.xlsx"

Use underscores (not spaces or hyphens) for maximum cross-platform compatibility. Keep names under 80 characters. Avoid special characters (ç, ã, é) in filenames — use ASCII equivalents (c, a, e) for portability, even though the content inside can use full Portuguese.

### Rule 5: Confirm save location to the user

After saving, always tell the user:
1. Where the file was saved (folder path, in user-friendly language — "the folder you selected", not raw system paths)
2. The version number
3. Provide a `computer://` link so they can open it directly

Example:
```
Salvo na sua pasta do projeto:
📄 TGN_Curva_ABC_Cotacoes_v01.xlsx
[Abrir arquivo](computer:///sessions/.../mnt/Projeto/01-Analises/TGN_Curva_ABC_Cotacoes_v01.xlsx)
```

## When Folders Are Read-Only

Sometimes a mounted folder is read-only (the user shared it for reading, not writing). When this happens:

1. Try the other mounted folder(s) if available
2. If all mounted folders are read-only, save to the scratchpad and use `present_files` to make it available to the user
3. Explicitly tell the user: "Your project folder is read-only so I saved it to the outputs area where you can access it."

## Working with Other Skills

This skill works alongside xlsx, docx, pptx, pdf, and other creation skills. The other skill handles the content creation; this skill handles where and how it gets saved. When using another skill to create a file:

1. Create the file in the scratchpad first (as a working copy)
2. Apply versioning logic to determine the final filename
3. Copy/save the final version to the user's mounted folder
4. Present with `present_files` if available
5. Confirm the save location to the user

## Quick Reference Checklist

Before finishing any task that produces a file:

- [ ] File saved to user's mounted folder (not just scratchpad)?
- [ ] Version suffix applied (_v01, _v02...)?
- [ ] Filename is descriptive and uses underscores?
- [ ] Subfolder is appropriate for the content type?
- [ ] User was told where the file lives?
- [ ] `computer://` link or `present_files` provided?
