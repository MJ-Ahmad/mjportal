চমৎকার পরিকল্পনা। আমি এটিকে দুই ধাপে ভাগ করব।

## ধাপ ১: assets → assets_copy তৈরি এবং JSON Pretty Format করা

স্ক্রিপ্টের নাম:

```text
prepare_quran_reader_v2_snapshot.py
```

সংরক্ষণ:

```text
~/source/repo/uqns/tools/dataset-analysis/
```

কাজ:

✅ `assets` → `assets_copy`

✅ সকল `.json` ফাইল Pretty Print

✅ UTF-8 Preserve

✅ `ensure_ascii=False`

✅ JSON Validation

✅ Processing Report

---

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from pathlib import Path
import shutil
import json

SOURCE_DIR = (
    Path.home()
    / "source/repo/uqns/src/test/quran-reader-v2"
)

ASSETS_DIR = SOURCE_DIR / "assets"

COPY_DIR = SOURCE_DIR / "assets_copy"


def pretty_json(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8"
        ) as f:

            data = json.load(f)

        with open(
            filepath,
            "w",
            encoding="utf-8"
        ) as f:

            json.dump(
                data,
                f,
                ensure_ascii=False,
                indent=2
            )

        return True

    except Exception as e:

        print(
            f"[ERROR] {filepath}: {e}"
        )

        return False


def main():

    print(
        "\nPreparing Quran Reader V2 Snapshot\n"
    )

    if COPY_DIR.exists():

        print(
            f"Removing existing:\n{COPY_DIR}"
        )

        shutil.rmtree(COPY_DIR)

    print(
        "\nCopying assets directory..."
    )

    shutil.copytree(
        ASSETS_DIR,
        COPY_DIR
    )

    json_files = list(
        COPY_DIR.rglob("*.json")
    )

    success = 0

    for file in json_files:

        if pretty_json(file):

            success += 1

    print()

    print(
        f"JSON Files Found: {len(json_files)}"
    )

    print(
        f"JSON Files Processed: {success}"
    )

    print(
        f"\nCreated:\n{COPY_DIR}\n"
    )


if __name__ == "__main__":
    main()
```

---

ব্যবহার:

```bash
cd ~/source/repo/uqns/tools/dataset-analysis

python3 prepare_quran_reader_v2_snapshot.py
```

---

এর ফলাফল হবে:

```text
src/test/quran-reader-v2/
├── assets
└── assets_copy
```

এবং:

```text
assets_copy/**/*.json
```

সব Human Readable হবে।

---

## এরপর

দ্বিতীয় ধাপে `analyze_quran_reader_v2.py` তৈরি করা হবে, যা:

✅ quran-reader-v2 Tree

✅ assets_copy Tree

✅ index.html Full

✅ dist/*.css Full

✅ dist/*.js Full

✅ reader architecture analysis

✅ তিন Mushaf Dataset summary

✅ manifest files

✅ selected JSON full content

✅ large JSON intelligent preview

✅ fonts metadata

✅ SVG metadata

✅ statistics

✅ architecture notes

সব মিলিয়ে একটি পূর্ণাঙ্গ:

```text
quran-reader-v2-snapshot.md
```

তৈরি করবে।
