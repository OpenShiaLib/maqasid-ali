# Source QA — maqasid-ali (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 168 |
| blocks | 5424 |
| source → extracted chars | 993,566 → 1,002,551 (0.0% lost) |
| print page markers | 586 |
| footnote refs / bodies | 1151 / 1145 |

## Blocking (0)

- none

## Warnings (9)

- duplicate chapter title x3: نتیجه کلام
- duplicate chapter title x2: دفع توهم
- duplicate chapter title x2: توضیح مطلب
- duplicate chapter title x2: فصل
- 54 paragraph(s) shorter than 12 chars — check for fragments
- 9 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب
- 64 footnote reference(s) with no body (first: ch-009: ['2'])
- 58 orphan footnote body(ies) (first: ch-009: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
