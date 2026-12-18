# Writing Thai technical prose that doesn't read like AI wrote it

The reference template (and Thai IT professionals generally) write in a specific register: direct,
operational, code-switched with English technical terms, and light on ceremony. LLMs writing Thai
tend to drift toward a more formal, hedged, translated-from-English register that's easy to spot.
This file is a spotting guide — read it before drafting, and re-read your draft against it before
calling the document done.

## The tells that give away AI-drafted Thai

**Transition-word padding.** Reaching for "ทั้งนี้", "อย่างไรก็ตาม", "นอกจากนี้" at the start of
paragraphs out of habit, not because a contrast or addition is actually being made. The reference
document almost never opens a paragraph this way — it just states the next fact.

**Summary bookends.** Opening with "ในเอกสารนี้จะกล่าวถึง..." or closing sections with "โดยสรุปแล้ว"
/ "กล่าวโดยสรุป". Real technical docs don't narrate themselves — they just present the section
and move on. If you want a wrap-up, do what the reference does: a short concrete checklist
(e.g. "สรุปขั้นตอนเวลาเกิดปัญหา") rather than a restated-in-words summary.

**Translated formality.** "เป็นสิ่งสำคัญที่จะต้องพิจารณา...", "ท่านสามารถดำเนินการได้โดย...",
"กรุณาทำการตรวจสอบ..." — these are calques of English sentence patterns. A Thai engineer writes
"ต้องตรวจสอบ...", "ให้ทำ...", "กด...". Shorter, imperative, no throat-clearing.

**Translating terms that Thai IT people don't translate.** The reference keeps Downtime, Query,
Rollback, Cutover, Load Balancer, Deploy, Full Load, Framework, Endpoint in English even in an
otherwise all-Thai sentence (e.g. "ควบคุม Downtime ให้อยู่ในระดับที่รับได้"). Translating these into
Thai (or conversely, translating everything that could stay in English) is one of the fastest ways
to sound like a non-native document. When in doubt, check whether the term would appear in an AWS
Thai console or a Thai job posting — if yes, keep it in English.

**Over-hedging factual statements.** "โดยทั่วไปแล้วอาจจะ...", "น่าจะเป็นไปได้ว่า..." on things that
are simply true or are direct instructions. State it plainly; save hedging for things that actually
are uncertain (e.g. capacity estimates, timing).

**Prose where the template would bullet.** The reference's instinct is: if it's a list of steps,
rules, facts, or options — bullet it (`List Bullet`), don't narrate it in a paragraph. AI drafts
often do the opposite, turning a natural bullet list into a run-on sentence joined by "ซึ่ง" and
"โดย". Conversely, don't bullet-ify things that are genuinely one flowing idea — the reference uses
`Normal` paragraphs for framing/explanation and bullets for the enumerable payload underneath it.

**Uniform sentence length.** Real technical writing has short imperative bullets ("กดปุ่ม Modify ที่
มุมขวาบน") sitting next to a longer explanatory sentence when one is needed. AI output tends to
normalize everything to medium-length, grammatically complete sentences. Let sentence length vary
with how much the point actually needs.

## Patterns worth copying directly from the reference

- Numbered headings mix Thai and English naturally: "1. วัตถุประสงค์และเครื่องมือ (Objective & Tools)".
- Notes are just the word "หมายเหตุ:" inline, not a callout box or a separate styled element.
- Step-by-step UI instructions read like someone actually clicking through the console:
  "ไปที่เมนู RDS ด้านซ้าย เลือก Databases ที่ต้องการแก้ไข" → "คลิกเลือก Database ของคุณ แล้วกดปุ่ม
  Modify ที่มุมขวาบน" — concrete menu names, concrete button labels, in sequence.
- Parenthetical asides clarify without derailing the sentence: "(เช่น History Logs, Master Data)",
  "(ไม่เกิน 20GB)".
- Config/code is dropped in verbatim, not described: `GRANT SYSADM ON DATABASE TO USER mig_user;`
  rather than "ใช้คำสั่งเพื่อให้สิทธิ์ SYSADM แก่ผู้ใช้".
- Screenshots get a one-line caption naming what's shown, not a paragraph explaining the image.

## A quick before/after

**Before (AI-sounding):** "ทั้งนี้ เพื่อให้มั่นใจว่าการโยกย้ายข้อมูลจะเป็นไปอย่างราบรื่น
ท่านควรพิจารณาดำเนินการตรวจสอบโครงสร้างฐานข้อมูลต้นทางก่อนที่จะทำการแปลงไปยังฐานข้อมูลปลายทาง"

**After (matches reference register):** "ก่อนแปลง Schema ต้อง Freeze DDL บน DB2 ต้นทางก่อน
เพื่อป้องกัน Schema Mismatch"

Same information, half the words, no filler, technical terms left in English, imperative mood.

## When you're done

Read the draft back and flag any sentence that:
1. Opens with a transition word doing no real work,
2. Could lose its first eight words with no loss of meaning,
3. Translates a term a Thai engineer would leave in English, or
4. Is a narrated list that should just be bullets (or vice versa).

Fix those before treating the document as final.
