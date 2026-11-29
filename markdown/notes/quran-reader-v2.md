আপনার বর্ণনা অনুযায়ী এটি `analyze_uqns_v1_snapshot.py`-এর মতো একটি **Application Module Preservation Tool**, তবে আরও বিশেষায়িত।

কারণ `quran-reader-v2`-এর মধ্যে রয়েছে:

- HTML Application
- CSS/JS Runtime
- Quran Reader Engine
- তিনটি Mushaf Dataset
- Juz-based JSON Database
- Web Fonts
- Rendering Library
- Reader Configuration

এবং সবচেয়ে গুরুত্বপূর্ণ বিষয়:

> `.json` ফাইলগুলো মানুষ পড়ার উপযোগী নয়, তাই Markdown রিপোর্টে সেগুলো Pretty Printed (indent=2) আকারে দেখাতে হবে।

---

# স্ক্রিপ্টের নাম

আমি নাম দিতাম:

```text
analyze_quran_reader_v2.py
```

এবং রাখতাম:

```text
~/source/repo/uqns/tools/dataset-analysis/
```

---

# আউটপুট

```text
~/source/repo/mjportal/markdown/notes/uqns/
└── quran-reader-v2-snapshot.md
```

---

# এই স্ক্রিপ্ট কী করবে

### 1. Tree

সম্পূর্ণ Directory Tree

---

### 2. Architecture Summary

স্বয়ংক্রিয় গঠন:

```md
Quran Reader V2

Contains:

- Reader UI
- Mushaf Engine
- JSON Database
- Rendering Assets
- Fonts
- Distribution Files
```

---

### 3. Full HTML

```html
index.html
```

পুরোপুরি

---

### 4. Full CSS

```css
dist/*.css
```

পুরোপুরি

---

### 5. Full JS

```javascript
dist/*.js
```

পুরোপুরি

---

### 6. JSON Files

সব JSON-এর ক্ষেত্রে:

```python
json.dumps(data, ensure_ascii=False, indent=2)
```

ব্যবহার করবে।

ফলে:

বর্তমান

```json
{"juz":1,"pages":[1,2]}
```

রিপোর্টে হবে

```json
{
  "juz": 1,
  "pages": [
    1,
    2
  ]
}
```

---

### 7. Large Juz Files

যদি JSON খুব বড় হয়:

```text
metadata
first section
middle section
last section
```

অথবা

```text
first 100 lines
last 100 lines
```

কারণ ৩০ জুজ × ৩ সেট × পূর্ণ JSON দিলে Markdown কয়েক GB হয়ে যেতে পারে।

---

### 8. Font Metadata

```text
*.woff2
```

Metadata

---

### 9. Image Metadata

```text
*.svg
```

Metadata

---

### 10. Statistics

```md
Total Files
Total JSON Files
Total Juz Files
Total Mushaf Variants
Total Size
```

---

# গুরুত্বপূর্ণ সিদ্ধান্ত

আমি সুপারিশ করছি:

### Full Content

```text
index.html
dist/*.css
dist/*.js
manifest.json
```

---

### Smart Content

```text
all json
```

এর জন্য:

```python
MAX_JSON_LINES = 400
```

- ≤400 line হলে পুরো JSON
- >400 line হলে:
  - first 120
  - middle 120
  - last 120

---

# README.md-তে নতুন যুক্ত হবে

Directory Structure Section-এ:

```text
├── analyze_quran_reader_v2.py
```

Application Snapshot Coverage-এ:

```md
| src/test/quran-reader-v2 | Quran Reader V2 standalone reading system preserving multiple Mushaf datasets and reader implementations |
```

Documentation Categories → Application Preservation Documentation:

```md
- Historical UQNS V1
- Quran Reader V2
```

---

# চূড়ান্ত সুপারিশ

আপনার বর্তমান Framework অনুযায়ী এখন `tools/dataset-analysis/`-এ মোট যুক্ত হওয়া উচিত:

```text
analyze_quran_text.py
analyze_quran_translations.py
analyze_quran_metadata.py
analyze_quran_fonts.py
analyze_quran_pages.py
analyze_branding_assets.py
analyze_uqns_v1_snapshot.py
analyze_quran_reader_v2.py
generate_all_reports.py
generate_readme_reference.py
```

এবং `analyze_quran_reader_v2.py`-এর মূল নকশা হবে:

> "Full Application Preservation + Human Readable JSON Documentation"

যাতে ভবিষ্যতে কেউ শুধুমাত্র `quran-reader-v2-snapshot.md` পড়েই পুরো Reader System-এর গঠন, Data Format, Rendering Logic এবং Mushaf Dataset Architecture বুঝতে পারে।
