# Structure of the default Metro Systems reference template

This document maps out the styling, hierarchy, and skeleton of standard Metro Systems technical deliverables (e.g., DB2 → Amazon RDS PostgreSQL migration architecture document, in Thai). When no custom reference file is supplied, use this styling specification.

## Named styles used in Word / Google Docs

| Style name | Used for |
|---|---|
| `Heading_CoverPages` | Cover page: version line, date line |
| `Heading 1` | Top-level chapters (e.g. "ขอบเขต / Scope", "เครื่องมือ AWS SCT และ AWS DMS") |
| `Heading 2` | Numbered subsections within a chapter (e.g. "1. วัตถุประสงค์และเครื่องมือ (Objective & Tools)") |
| `Heading 3` | Sub-subsections / named tools or phases (e.g. "Phase 1: Preparation & DEV Environment") |
| `Heading 4` | Deep procedural steps within a Heading 3 (e.g. "1. สร้าง Custom Parameter Group ใหม่") |
| `Normal` | Body prose, notes, code/SQL snippets, image captions |
| `List Bullet` | Enumerated details, procedural steps, sub-points — this is the workhorse style; most content lives here, not in prose paragraphs |
| `List Paragraph` | Occasional plain indented text that isn't bulleted |
| `Grid Table 4 Accent 1` | All structured tables (DB inventory, data type mapping, security group rules) |
| `toc 1` / `toc 2` / `toc 3` | Table of contents entries (Word TOC field — regenerate/update after editing, don't hand-type page numbers) |
| `Header` / `Footer` / `page number` | Running header/footer and page numbers |
| `Title` / `Strong1` | Available but not the primary cover styles — the cover actually uses plain `Normal` runs with manual bold/size for the big title lines, plus `Heading_CoverPages` for version/date |

## Document skeleton (in order)

1. **Cover page** — title ("High Level Architecture"), English subtitle, Thai description line,
   a long one-sentence Thai summary of the whole document's purpose, then "FOR", then the company
   name ("Metro Systems Corporation Public Company Limited"), then `Heading_CoverPages` paragraphs
   for "Version X.X" and the date.
2. **Table of contents** — heading "สารบัญ / Table of Contents" followed by a TOC field.
3. **Body chapters**, each a `Heading 1`, containing a mix of:
   - Short `Normal` intro paragraphs framing the section
   - `Heading 2` / `Heading 3` / `Heading 4` subdivisions
   - `List Bullet` items for anything procedural or enumerable (this is the default — prefer
     bullets over prose whenever you're listing steps, rules, or facts)
   - `Grid Table 4 Accent 1` tables for anything tabular (mappings, port/protocol rules, inventories)
   - Occasional inline code/config shown as plain `Normal` paragraphs (e.g. `GRANT SYSADM ON
     DATABASE TO USER mig_user;`)
   - Screenshot captions as a standalone `Normal` line like "ตัวอย่างหน้าจอ CloudWatch Monitoring
     สำหรับ Amazon RDS" sitting next to where an image would go
   - `หมายเหตุ:` (note:) is not a separate style — it's just the literal Thai word prefixing a
     `Normal` or `List Bullet` paragraph when calling out a caveat
4. Typical Chapters pattern:
   - Scope / Overview
   - Tool primer (what is X, what is Y)
   - Migration / Architecture Strategy
   - Phased Work Plan
   - Rollback Strategy
   - Technical Mapping Appendix
   - Performance Monitoring Guide
   - Security Requirements
