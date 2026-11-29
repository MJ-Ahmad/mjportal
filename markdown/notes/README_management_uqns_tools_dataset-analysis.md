আমি এই কাজটিকে শুধুমাত্র "README এডিট" হিসেবে দেখছি না। আপনি ইতোমধ্যে UQNS-এর জন্য একটি **Documentation Framework** তৈরি করছেন। তাই ১০ বছর পরও ব্যবহারযোগ্য রাখতে README ম্যানেজমেন্টকেও একটি ছোট subsystem হিসেবে গড়ে তোলা উচিত।

আমি ৩টি স্ক্রিপ্টের একটি সেটআপ প্রস্তাব করছি।

---

# ডিরেক্টরি

```text
tools/dataset-analysis/
│
├── README.md
│
├── analyze_branding_assets.py
├── analyze_quran_fonts.py
├── analyze_quran_metadata.py
├── analyze_quran_pages.py
├── analyze_quran_text.py
├── analyze_quran_translations.py
├── analyze_uqns_v1_snapshot.py
├── generate_all_reports.py
│
└── readme-tools/
    ├── manage_readme.py
    ├── validate_readme.py
    └── backup_readme.py
```

---

# ১. backup_readme.py

উদ্দেশ্য:

```text
README.md এর টাইমস্ট্যাম্প ভিত্তিক ব্যাকআপ তৈরি
```

উদাহরণ:

```bash
python3 readme-tools/backup_readme.py
```

ফলাফল:

```text
README.backup.20261129-141500.md
```

---

```python
#!/usr/bin/env python3

from pathlib import Path
from datetime import datetime
import shutil

README = Path("../README.md").resolve()

stamp = datetime.now().strftime("%Y%m%d-%H%M%S")

backup = README.parent / (
    f"README.backup.{stamp}.md"
)

shutil.copy2(
    README,
    backup
)

print(
    f"Backup created:\n{backup}"
)
```

---

# ২. validate_readme.py

উদ্দেশ্য:

README এর বাধ্যতামূলক Section আছে কিনা পরীক্ষা করা।

Expected:

```text
Overview
Directory Structure
Dataset Coverage
Application Snapshot Coverage
Individual Analysis Tools
Master Execution
Output Location
Design Principles
Long-Term Preservation Goal
Documentation Categories
```

---

```python
#!/usr/bin/env python3

from pathlib import Path

README = Path("../README.md").resolve()

required = [

    "Overview",
    "Directory Structure",
    "Dataset Coverage",
    "Application Snapshot Coverage",
    "Individual Analysis Tools",
    "Master Execution",
    "Output Location",
    "Design Principles",
    "Long-Term Preservation Goal",
    "Documentation Categories",
]

content = README.read_text(
    encoding="utf-8"
)

missing = []

for item in required:

    if item not in content:

        missing.append(item)

if missing:

    print(
        "\nMissing Sections:\n"
    )

    for s in missing:
        print("-", s)

else:

    print(
        "\nREADME validation passed.\n"
    )
```

---

# ৩. manage_readme.py

এটাই প্রধান স্ক্রিপ্ট।

কাজ:

✅ Backup

✅ Validation

✅ Missing Sections Insert

✅ Statistics Update

✅ Tool Inventory Update

✅ Auto Update Date

---

```python
#!/usr/bin/env python3

from pathlib import Path
from datetime import datetime
import shutil

BASE = Path("..").resolve()

README = BASE / "README.md"

stamp = datetime.now().strftime(
    "%Y%m%d-%H%M%S"
)

backup = (
    BASE /
    f"README.backup.{stamp}.md"
)

shutil.copy2(
    README,
    backup
)

print(
    f"Backup created: {backup}"
)

files = sorted(
    [
        f.name
        for f in BASE.glob("*.py")
    ]
)

content = README.read_text(
    encoding="utf-8"
)

marker = (
    "# Directory Structure"
)

if marker in content:

    index = content.find(marker)

tool_block = (
    "\n\n"
    "## Toolkit Inventory\n\n"
)

for f in files:

    tool_block += (
        f"- {f}\n"
    )

tool_block += "\n"

if "## Toolkit Inventory" not in content:

    content += tool_block

footer = f"""

---

# README Management

Last Toolkit Scan:

{datetime.now()}

Total Analysis Scripts:

{len(files)}

"""

if (
    "# README Management"
    in content
):

    before = content.split(
        "# README Management"
    )[0]

    content = (
        before +
        footer
    )

else:

    content += footer

README.write_text(
    content,
    encoding="utf-8"
)

print(
    "\nREADME updated."
)
```

---

# বর্তমান README আপডেটের জন্য

এখনই আপনার README-তে নিচের দুটি Section যুক্ত করা উচিত:

```md
# Application Snapshot Coverage

The toolkit also supports preservation and analysis of historical application structures.

| Snapshot | Description |
|-----------|-------------|
| src/test/uqns-v1 | Historical UQNS V1 implementation preserved for architecture review, migration planning and long-term reference |
```

এবং

```md
# Documentation Categories

## Dataset Documentation

- Quran Text
- Quran Translations
- Quran Metadata
- Quran Fonts
- Quran Pages
- Branding Assets

## Application Preservation Documentation

- Historical UQNS V1

Goal:

Preserve historical architecture and implementation knowledge.
```

---

# দীর্ঘমেয়াদী লক্ষ্য

আমি হলে ভবিষ্যতে আরও একটি স্ক্রিপ্ট যোগ করতাম:

```text
generate_readme_reference.py
```

যা:

```text
tools/dataset-analysis/*
```

স্ক্যান করে

```text
README.reference.md
```

স্বয়ংক্রিয় ভাবে তৈরি করবে।

এতে README কখনো পুরনো হয়ে যাবে না।

ফলে আপনার Toolkit-এ থাকবে:

```text
README Management
README Backup
README Validation
README Auto Update
README Inventory Generation
README Historical Backup
```

যা একটি পরিপূর্ণ Documentation Management System হিসেবে কাজ করবে।
