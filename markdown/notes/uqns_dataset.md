আমি মনে করি আপনি এখন যে অবস্থায় আছেন, সেটি সাধারণ "কিছু স্ক্রিপ্ট লিখে রাখা" পর্যায় নয়। আপনি আসলে **UQNS Dataset Documentation Framework** তৈরি করছেন। তাই স্ক্রিপ্টগুলোর নাম, অবস্থান, উদ্দেশ্য, সংস্করণ ও ডকুমেন্টেশন এমনভাবে সাজানো উচিত যাতে ১০ বছর পরও নতুন একজন ডেভেলপার বুঝতে পারেন:

> "এই স্ক্রিপ্টগুলো প্রজেক্টের Data Intelligence ও Documentation Pipeline-এর অংশ।"

## আমি যেভাবে সাজাতাম

### ডিরেক্টরি

```text
~/source/repo/uqns/
│
├── tools/
│   └── dataset-analysis/
│       ├── analyze_quran_text.py
│       ├── analyze_quran_translations.py
│       ├── analyze_quran_metadata.py
│       ├── analyze_quran_fonts.py
│       ├── analyze_quran_pages.py
│       ├── analyze_branding_assets.py
│       ├── generate_all_reports.py
│       └── README.md
│
├── data/
├── src/
├── docs/
└── ...
```

---

# কেন tools/dataset-analysis/

কারণ এই স্ক্রিপ্টগুলো:

- Application Logic নয়
- Runtime Code নয়
- Deployment Code নয়

এগুলো Documentation / Inspection / Analysis Tools।

তাই `tools/`-ই সবচেয়ে উপযুক্ত স্থান।

---

# ছয়টি স্ক্রিপ্টের আদর্শ নাম

বর্তমান নাম | প্রস্তাবিত নাম
---|---
data_text.py | analyze_quran_text.py
data_translations.py | analyze_quran_translations.py
data_metadata.py | analyze_quran_metadata.py
data_font.py | analyze_quran_fonts.py
data_pages.py | analyze_quran_pages.py
data_assets.py | analyze_branding_assets.py

---

# আরও উন্নত কাঠামো

```text
tools/
└── dataset-analysis/
    ├── quran/
    │   ├── analyze_quran_text.py
    │   ├── analyze_quran_translations.py
    │   ├── analyze_quran_metadata.py
    │   ├── analyze_quran_fonts.py
    │   └── analyze_quran_pages.py
    │
    ├── branding/
    │   └── analyze_branding_assets.py
    │
    ├── generate_all_reports.py
    └── README.md
```

এটি ভবিষ্যৎ-বান্ধব।

---

# generate_all_reports.py

এরকম একটি Master Script রাখার পরামর্শ দেব:

```python
#!/usr/bin/env python3

import subprocess

scripts = [
    "analyze_quran_text.py",
    "analyze_quran_translations.py",
    "analyze_quran_metadata.py",
    "analyze_quran_fonts.py",
    "analyze_quran_pages.py",
    "analyze_branding_assets.py",
]

for script in scripts:

    print(f"\nRunning {script}\n")

    subprocess.run(
        ["python3", script],
        check=False
    )

print("\nAll reports generated.\n")
```

ফলে:

```bash
python3 generate_all_reports.py
```

এক কমান্ডে সব রিপোর্ট তৈরি হবে।

---

# README.md

একটি সংক্ষিপ্ত README অত্যন্ত গুরুত্বপূর্ণ।

উদাহরণ:

```md
# UQNS Dataset Analysis Toolkit

Purpose:

Generate long-term documentation and technical
reports for all datasets used by UQNS.

Reports Generated:

- Quran Text Analysis
- Quran Translation Analysis
- Quran Metadata Analysis
- Quran Font Analysis
- Quran Pages Analysis
- Branding Asset Analysis

Output Directory:

~/source/repo/mjportal/markdown/notes/YYYY.MM.DD/

Usage:

python3 generate_all_reports.py
```

---

# আরও দীর্ঘমেয়াদী সিদ্ধান্ত

আমি ব্যক্তিগতভাবে ভবিষ্যতের জন্য এভাবে নামকরণ করতাম:

```text
tools/dataset-analysis/
```

কারণ ভবিষ্যতে যুক্ত হতে পারে:

```text
analyze_api.py
analyze_database.py
analyze_search_index.py
analyze_navigation_data.py
analyze_tajweed_assets.py
analyze_audio_dataset.py
```

এবং সবকিছু একই Analysis Framework-এর অংশ থাকবে।

---

# আমার চূড়ান্ত সুপারিশ

আপনার বর্তমান ৬টি স্ক্রিপ্টকে নিচের স্থানে রাখুন:

```text
~/source/repo/uqns/tools/dataset-analysis/
```

নাম দিন:

```text
analyze_quran_text.py
analyze_quran_translations.py
analyze_quran_metadata.py
analyze_quran_fonts.py
analyze_quran_pages.py
analyze_branding_assets.py
```

এবং একই ডিরেক্টরিতে রাখুন:

```text
generate_all_reports.py
README.md
```

এটি এমন একটি কাঠামো যা একজন ডেভেলপার ১০ বছর পরও দেখে বুঝবেন:

> "এগুলো UQNS-এর Dataset Documentation & Analysis Pipeline-এর অফিসিয়াল টুলস।"
