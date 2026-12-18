---
name: thai-technical-docx
description: "Creates and edits Thai-language technical Word documents (.docx) -- architecture designs, migration/rollout plans, monitoring or operations guides, security requirement docs, and similar IT deliverables -- so the file visually matches a reference template (cover page, heading hierarchy, table of contents, bullet lists, styled tables) and reads in natural professional Thai technical writing instead of an obviously AI-drafted document. Defaults to the Metro Systems reference template style when no other sample is given; if the user attaches or points at their own reference .docx, follow that file's style instead. Use this whenever someone asks for a Thai technical report, IT architecture document, migration plan, or similar Word deliverable, especially when they say things like 'ทำให้เหมือนไฟล์เดิม', 'ตามฟอร์แมตนี้', 'สไตล์เดียวกับที่แนบมา', or want the Thai writing to not read like AI produced it."
---

# Thai Technical Word Documents (.docx) Matched to Reference Style

This skill has two critical objectives:
1. **Visual & Structural Fidelity**: Match the formatting, hierarchy, and styling of a real Metro Systems-style technical deliverable (or user-provided reference `.docx`).
2. **Natural Thai IT Technical Tone**: Write Thai prose that reads like an experienced Thai IT engineer wrote it—not a mechanical translation or generic AI draft.

---

## Step 1: Identify the Reference Template

1. **User-Provided Template**: If the user provides, attaches, or describes a `.docx` file in the chat, use that as the primary reference for styles, font choices, cover page, and layout.
2. **Default Template (Metro Systems Style)**: If no reference file is provided, use the standard Metro Systems AWS DB2-to-RDS-PostgreSQL migration architecture document styling described in `references/docx_structure.md`.

---

## Step 2: Structure and Styling Guidelines

### Document Skeleton Hierarchy
1. **Cover Page**:
   - Title (e.g., "High Level Architecture")
   - English Subtitle
   - Thai Description Line & single-sentence summary
   - "FOR" followed by company name (e.g., "Metro Systems Corporation Public Company Limited")
   - Document version (e.g., "Version 1.0") and Date
2. **Table of Contents (สารบัญ)**: Heading "สารบัญ / Table of Contents" followed by TOC field.
3. **Body Chapters**:
   - `Heading 1`: Top-level chapters (e.g., "ขอบเขต / Scope", "สถาปัตยกรรมระบบ")
   - `Heading 2`: Numbered subsections (e.g., "1. วัตถุประสงค์และเครื่องมือ (Objective & Tools)")
   - `Heading 3`: Sub-subsections or phases (e.g., "Phase 1: Preparation & DEV Environment")
   - `Heading 4`: Deep procedural steps
   - `Normal`: Body paragraphs, introductory framing, code snippets, notes, image captions
   - `List Bullet`: Bullet points for steps, rules, and enumerable items (preferred over dense paragraphs)
   - `Grid Table 4 Accent 1`: Structured data tables (port mappings, DB parameters, matrices)

### Document Formatting & Generation Rules
- **Style Reuse**: Use exact standard style names (`Heading 1`, `Heading 2`, `Normal`, `List Bullet`, `Grid Table 4 Accent 1`, etc.).
- **TOC**: Include table of contents formatting; note to the user to update fields in Microsoft Word / Google Docs if needed.
- **Tables & Bullets**: Use structured markdown tables and bulleted lists representing the target Word styles.

---

## Step 3: Professional Thai Technical Writing Style

Read `references/thai_writing_style.md` before drafting. Follow these core principles:

1. **Avoid AI Filler & Transition Padding**:
   - Do **NOT** start sentences with filler like "ทั้งนี้", "อย่างไรก็ตาม", "นอกจากนี้", "เป็นสิ่งสำคัญที่จะต้อง..." unless strictly necessary.
   - State facts and instructions directly.
2. **No Summary Bookends**:
   - Avoid "ในเอกสารนี้จะกล่าวถึง..." or "โดยสรุปแล้ว...".
   - Use concrete checklists or direct action items instead.
3. **Preserve Industry-Standard English Terms**:
   - Keep technical terms in English where Thai IT professionals commonly do (e.g., *Downtime, Cutover, Rollback, Query, Load Balancer, Deploy, Endpoint, Schema, Freeze DDL, Full Load*).
4. **Direct & Imperative Instructions**:
   - Write "ต้องตรวจสอบ...", "ให้ตั้งค่า...", "คลิก..." instead of verbose formal phrases like "ท่านสามารถดำเนินการได้โดย...".
5. **Bullets over Narrative Paragraphs**:
   - Use bullet points (`List Bullet`) for steps, lists, and rules. Reserve `Normal` paragraphs for concise framing.
6. **Inline Notes**:
   - Format notes simply with `หมายเหตุ:` at the beginning of the line.

---

## Step 4: Quality & Verification Checklist

Before finalizing any document:
- [ ] **Formatting**: Does the document follow the heading hierarchy (`Heading 1` to `Heading 4`) and use proper table/bullet styles?
- [ ] **Tone**: Does the Thai sound direct, natural, and professional like an IT engineer?
- [ ] **No AI Tells**: Check that there are no unnecessary transition words ("ทั้งนี้", "นอกจากนี้"), no verbose throat-clearing, and no over-hedged statements.
- [ ] **Technical Terms**: Are standard IT terms properly kept in English?

---

## Reference Files
- `references/docx_structure.md`: Style names and document skeleton of the default template.
- `references/thai_writing_style.md`: Spotting guide and rules for natural Thai technical writing.
