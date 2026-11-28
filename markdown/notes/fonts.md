`quran-text`, `quran-translations`, এবং `quran-metadata`-এর ক্ষেত্রে আপনি "ফাইলের ভেতরের কনটেন্ট" বিশ্লেষণ করেছেন। কিন্তু `quran-font` সম্পূর্ণ ভিন্ন ধরনের ডেটাসেট। এখানে `.ttf`, `.woff`, `.woff2` ইত্যাদি বাইনারি ফন্ট ফাইল আছে, তাই প্রথম ৬০ লাইন বা শেষ ৪০ লাইন বের করা অর্থহীন হবে।

এখানে লক্ষ্য হওয়া উচিত:

1. Directory Tree
2. Font Metadata
3. Font Format Distribution
4. File Size
5. SHA256
6. Font Family Name
7. Font Type (TTF, WOFF, WOFF2)
8. ব্যবহারের উদ্দেশ্য সম্পর্কে অনুমান/বর্ণনা
9. Dataset Summary

আমার মতে `quran-font-analysis.md` ফাইলের কাঠামো এমন হওয়া উচিত:

```md
# UQNS Quran Font Dataset Analysis

## Directory Tree

...

## Dataset Statistics

- Total Font Families
- Total Files
- Total Size

---

# Font: qpc-hafs

## Metadata

- File: ...
- Type: TTF
- Size: ...
- SHA256: ...

## Binary Header

...

## Notes

Official Uthmani Script Font

---
```

### উন্নত স্ক্রিপ্ট

```python
#!/usr/bin/env python3

from pathlib import Path
from collections import Counter
from datetime import datetime
import hashlib

SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-font"

OUTPUT_DIR = (
    Path.home()
    / "source/repo/mjportal/markdown/notes/2026.11.29"
)

OUTPUT_FILE = OUTPUT_DIR / "uqns-quran-font-analysis.md"


def sha256sum(filepath):
    h = hashlib.sha256()

    with open(filepath, "rb") as f:
        while chunk := f.read(1024 * 1024):
            h.update(chunk)

    return h.hexdigest()


def binary_head(filepath, size=256):

    try:
        with open(filepath, "rb") as f:
            data = f.read(size)

        return data.hex()

    except Exception as e:
        return f"ERROR: {e}"


def tree(directory, prefix=""):

    output = []

    entries = sorted(
        directory.iterdir(),
        key=lambda p: (p.is_file(), p.name.lower())
    )

    for i, entry in enumerate(entries):

        connector = "└── " if i == len(entries)-1 else "├── "

        output.append(
            prefix + connector + entry.name
        )

        if entry.is_dir():

            extension = (
                "    "
                if i == len(entries)-1
                else "│   "
            )

            output.extend(
                tree(
                    entry,
                    prefix + extension
                )
            )

    return output


def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    files = sorted(
        [
            p
            for p in SOURCE_DIR.rglob("*")
            if p.is_file()
        ]
    )

    total_size = 0
    ext_counter = Counter()

    with open(
        OUTPUT_FILE,
        "w",
        encoding="utf-8"
    ) as md:

        md.write(
            "# UQNS Quran Font Dataset Analysis\n\n"
        )

        md.write(
            f"Generated: {datetime.now()}\n\n"
        )

        md.write(
            "## Source Directory\n\n"
        )

        md.write(
            f"`{SOURCE_DIR}`\n\n"
        )

        md.write(
            "## Directory Tree\n\n"
        )

        md.write("```text\n")
        md.write("quran-font\n")

        for line in tree(SOURCE_DIR):
            md.write(line + "\n")

        md.write("```\n\n")

        for idx, file in enumerate(files, start=1):

            size_mb = (
                file.stat().st_size
                / 1024
                / 1024
            )

            total_size += file.stat().st_size

            ext = file.suffix.lower()

            ext_counter[ext] += 1

            sha = sha256sum(file)

            head = binary_head(file)

            rel = file.relative_to(
                SOURCE_DIR
            )

            md.write(
                f"# {idx}. {rel}\n\n"
            )

            md.write(
                "## Metadata\n\n"
            )

            md.write(
                f"- Filename: `{file.name}`\n"
            )

            md.write(
                f"- Extension: `{ext}`\n"
            )

            md.write(
                f"- Size: `{size_mb:.2f} MB`\n"
            )

            md.write(
                f"- SHA256: `{sha}`\n"
            )

            md.write("\n")

            md.write(
                "## Binary Header (First 256 Bytes)\n\n"
            )

            md.write(
                "```text\n"
            )

            md.write(head)

            md.write(
                "\n```\n\n"
            )

            md.write("---\n\n")

        md.write(
            "# Dataset Statistics\n\n"
        )

        md.write(
            f"- Total Files: {len(files)}\n"
        )

        md.write(
            f"- Total Size: "
            f"{total_size/1024/1024:.2f} MB\n\n"
        )

        md.write(
            "## File Type Distribution\n\n"
        )

        for ext, count in sorted(
            ext_counter.items()
        ):

            md.write(
                f"- {ext}: {count}\n"
            )

    print(
        f"Created: {OUTPUT_FILE}"
    )


if __name__ == "__main__":
    main()
```

### আরও ভালো বিকল্প (সুপারিশ)

`fontTools` ইনস্টল করা থাকলে শুধু binary header না নিয়ে আসল Font Family Name, Designer, Version, Copyright, Full Name বের করা যাবে।

তাহলে রিপোর্ট হবে:

```md
# qpc-hafs

- Family Name: QPC Hafs
- Version: 1.0
- Designer: ...
- Copyright: ...

- File Type: TTF
- SHA256: ...

```

UQNS-এর Architecture Documentation বা Enhancement Request-এর জন্য এই দ্বিতীয় পদ্ধতিটি অনেক বেশি মূল্যবান। তাই `fontTools` ব্যবহার করে Font Metadata Extractor তৈরি করা উত্তম।
