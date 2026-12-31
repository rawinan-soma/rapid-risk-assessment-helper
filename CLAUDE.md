## กฎของ project

### ก่อนเริ่ม
- อ่าน primary-project-brief.md ก่อนวางแผนทุกครั้ง
- งานที่ขัดกับข้อ "ไม่ทำอะไร" หรือ "แตะไม่ได้" ให้หยุดแล้วถาม

### ระหว่างทำ
- ทำเฉพาะที่ ticket ระบุ เจอเรื่องอื่นให้เสนอเป็น issue ใหม่
- ถ้า spec ไม่ได้ตอบและย้อนกลับยาก ให้เสนอ 2 ถึง 3 ทางแล้วรอ
- ถ้าย้อนกลับง่าย ให้เลือกเองแล้วจดเหตุผลใน PR
- ใช้ข้อมูลสมมติเท่านั้น

### ก่อนบอกว่าเสร็จ
- ตรวจ AC ทีละข้อด้วยการรันจริง พร้อมหลักฐาน
- ข้อไหนไม่ได้ตรวจ ให้บอกตรงๆ
- ห้ามแก้หรือลบ test เพื่อให้ผ่าน

### คำสั่ง
- รัน:
- test:
- ตรวจแบบผู้ใช้:

## Agent skills

### Issue tracker

Issues and specs live in this repo's GitHub Issues, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

@.claude/pstack-models.md
