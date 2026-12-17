# Source QA — maqasid-ali (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 168 |
| blocks | 5085 |
| source → extracted chars | 923,882 → 924,573 (0.0% lost) |
| print page markers | 586 |
| footnote refs / bodies | 1158 / 1158 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x3: نتیجه کلام
- duplicate chapter title x2: دفع توهم
- duplicate chapter title x2: توضیح مطلب
- duplicate chapter title x2: فصل
- 49 paragraph(s) shorter than 12 chars — check for fragments
- 9 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
