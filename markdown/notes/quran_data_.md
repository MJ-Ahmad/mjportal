এখন আপনার UQNS প্রকল্পের বিবর্তন বিবেচনা করলে `data/quran` আগের `quran-reader`, `quran-pages`, `quran-text` ইত্যাদির মতো একটি সাধারণ ডেটাসেট নয়।

এটি দেখতে অনেকটা একটি **Quran Runtime Library / SDK / Distribution Package** এর মতো:

- `index.html` → Demo / Entry Point
- `css/` → Styling Layer
- `js/` → Runtime Layer
- `dist/*.js` → Bundled Library
- `dist/*.d.ts` → TypeScript Definitions
- `dist/i18n/` → Internationalization Runtime
- `dist/surah.*.js` → Multilingual Surah Metadata
- `package.json` → Package Metadata
- `favicon.ico` → Browser Asset

---

## আমার সুপারিশ

এটির জন্য নতুন স্ক্রিপ্ট:

```text
tools/dataset-analysis/analyze_quran_sdk.py
```

কারণ:

```text
analyze_quran_dataset.py
```

নামটি বিভ্রান্তিকর হবে।

এখানে আসলে বিশ্লেষণ হচ্ছে:

```text
Quran Runtime Package
Quran JavaScript Library
Quran Metadata SDK
```

---

## রিপোর্টের নাম

```text
quran-sdk-analysis.md
```

---

## স্ক্রিপ্ট কী করবে?

### ১. Directory Tree

সম্পূর্ণ Tree

---

### ২. Package Analysis

```text
package.json
```

পূর্ণাঙ্গ

---

### ৩. index.html

পূর্ণাঙ্গ

---

### ৪. css/*.css

পূর্ণাঙ্গ

---

### ৫. js/*.js

পূর্ণাঙ্গ

---

### ৬. dist/*.d.ts

পূর্ণাঙ্গ

কারণ API Documentation

---

### ৭. dist/*.js

Smart Mode

ছোট হলে:

```text
Full Content
```

বড় হলে:

```text
First 80 lines
Middle 20 lines
Last 60 lines
```

---

### ৮. i18n

পূর্ণাঙ্গ

---

### ৯. surah.xx.js

এখানে বিশেষ বিশ্লেষণ প্রয়োজন।

সব ভাষার পূর্ণ কনটেন্ট না দিয়ে:

```text
Metadata
First 50
Middle 10
Last 40
```

---

### ১০. Lists Files

যেমন:

```text
HafsLists-DF8skTd1.js
WarshLists-CP2y__QO.js
QalunLists-CTNXMwqf.js
...
```

এইগুলির জন্য:

```text
Full যদি ≤ 300 lines
নইলে Preview
```

---

### ১১. Statistics

```text
Total JS
Total DTS
Total Languages
Total Riwaya
Total Runtime Files
```

---

## README.md আপডেট

এখন README তে আরও একটি Dataset যুক্ত হওয়া উচিত।

### Dataset Coverage

যোগ হবে:

```md
| data/quran | Quran Runtime SDK, Metadata Library and Distribution Package |
```

---

### Documentation Categories

Dataset Documentation এর মধ্যে যোগ:

```md
- Quran SDK Package
```

---

## ভবিষ্যৎ কাঠামো

আপনার `tools/dataset-analysis` এখন প্রায় সম্পূর্ণ একটি Documentation Framework:

```text
analyze_quran_text.py
analyze_quran_translations.py
analyze_quran_metadata.py
analyze_quran_fonts.py
analyze_quran_pages.py
analyze_branding_assets.py

analyze_quran_sdk.py

analyze_uqns_v1_snapshot.py
analyze_quran_reader_compact.py

generate_all_reports.py
generate_readme_reference.py
```

এবং দীর্ঘমেয়াদে আমি এটিকে README-তে এই নামে পরিচয় করাতাম:

```text
UQNS Documentation, Analysis and Preservation Toolkit
```

কারণ এখন এটি শুধু Dataset Analysis নয়, বরং:

- Dataset Documentation
- Runtime SDK Documentation
- Application Preservation
- Historical Snapshot Archive
- Contributor Onboarding
- Architecture Review

সবকিছু কাভার করছে।
