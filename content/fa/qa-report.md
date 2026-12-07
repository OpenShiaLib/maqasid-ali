# Source QA — maqasid-ali (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 134 |
| blocks | 7513 |
| source → extracted chars | 1,002,437 → 1,002,652 (-0.021% lost) |
| print page markers | 586 |
| footnote refs / bodies | 1164 / 1158 |

## Blocking (0)

- none

## Warnings (8)

- duplicate chapter title x4: اشاره
- duplicate chapter title x3: نتیجه کلام
- duplicate chapter title x2: دفع توهم
- duplicate chapter title x2: توضیح مطلب
- 109 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب
- 6 footnote reference(s) with no body (first: ch-058: ['3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
