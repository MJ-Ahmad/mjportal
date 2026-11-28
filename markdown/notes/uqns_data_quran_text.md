আপনার উদ্দেশ্য অনুযায়ী একটি Python স্ক্রিপ্ট দরকার যা:

1. `data/quran-text` এর সম্পূর্ণ tree structure Markdown-এ সংরক্ষণ করবে।
2. প্রত্যেক ফাইলের:
   - প্রথম 40 লাইন
   - শেষ 40 লাইন
   সংগ্রহ করবে।
3. Markdown ফাইলে সুন্দরভাবে উপস্থাপন করবে।
4. আউটপুট ফাইল সংরক্ষণ করবে:
   ```
   ~/source/repo/mjportal/markdown/notes/2026.11.29/
   ```
5. UTF-8 (আরবি টেক্সট) ঠিকমতো হ্যান্ডেল করবে।
6. বড় ফাইলের ক্ষেত্রে পুরো ফাইল না কপি করে শুধুমাত্র head/tail রাখবে।

নিচের স্ক্রিপ্টটি ব্যবহার করতে পারেন।

```python
#!/usr/bin/env python3

from pathlib import Path
from datetime import datetime

SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-text"
OUTPUT_DIR = Path.home() / "source/repo/mjportal/markdown/notes/2026.11.29"

HEAD_LINES = 40
TAIL_LINES = 40


def build_tree(root: Path, prefix=""):
    lines = []

    items = sorted(root.iterdir(), key=lambda p: (p.is_file(), p.name.lower()))

    for i, item in enumerate(items):
        connector = "└── " if i == len(items) - 1 else "├── "

        lines.append(prefix + connector + item.name)

        if item.is_dir():
            extension = "    " if i == len(items) - 1 else "│   "
            lines.extend(build_tree(item, prefix + extension))

    return lines


def read_head_tail(file_path, head=40, tail=40):
    try:
        with open(file_path, "r", encoding="utf-8", errors="replace") as f:
            content = f.readlines()

        return (
            "".join(content[:head]),
            "".join(content[-tail:]) if len(content) > tail else "".join(content),
            len(content),
        )

    except Exception as e:
        return f"[ERROR] {e}", "", 0


def main():
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)

    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    output_file = OUTPUT_DIR / f"uqns-quran-text-analysis-{timestamp}.md"

    files = sorted([p for p in SOURCE_DIR.rglob("*") if p.is_file()])

    with open(output_file, "w", encoding="utf-8") as md:

        md.write("# UQNS Quran Text Dataset Analysis\n\n")

        md.write("## Source Directory\n\n")
        md.write(f"`{SOURCE_DIR}`\n\n")

        md.write("## Directory Tree\n\n")
        md.write("```text\n")
        md.write("quran-text\n")

        for line in build_tree(SOURCE_DIR):
            md.write(line + "\n")

        md.write("```\n\n")

        md.write("---\n\n")

        md.write(f"## Files Overview ({len(files)} files)\n\n")

        for idx, file_path in enumerate(files, start=1):

            relative_path = file_path.relative_to(SOURCE_DIR)

            head_text, tail_text, total_lines = read_head_tail(
                file_path,
                HEAD_LINES,
                TAIL_LINES,
            )

            size_mb = file_path.stat().st_size / (1024 * 1024)

            md.write(f"# {idx}. {relative_path}\n\n")

            md.write("## Metadata\n\n")

            md.write(f"- File: `{relative_path}`\n")
            md.write(f"- Size: `{size_mb:.2f} MB`\n")
            md.write(f"- Lines: `{total_lines}`\n\n")

            md.write("## First 40 Lines\n\n")

            md.write("```\n")
            md.write(head_text.strip())
            md.write("\n```\n\n")

            md.write("## Last 40 Lines\n\n")

            md.write("```\n")
            md.write(tail_text.strip())
            md.write("\n```\n\n")

            md.write("---\n\n")

    print(f"\nGenerated:\n{output_file}\n")


if __name__ == "__main__":
    main()
```

### এটি চালালে যা পাবেন

Markdown রিপোর্টের গঠন হবে:

```md
# UQNS Quran Text Dataset Analysis

## Source Directory

~/source/repo/uqns/data/quran-text

## Directory Tree

```text
quran-text
├── SQL-MySql-dump-file
│   ├── quran-simple-clean.sql
...
```

---

# 1. text-file/quran-simple.txt

## Metadata

- File: text-file/quran-simple.txt
- Size: 1.82 MB
- Lines: 6236

## First 40 Lines

```text
1|1|بسم الله الرحمن الرحيم
...
```

## Last 40 Lines

```text
114|6|من الجنة والناس
...
```

---
```

### আমার সুপারিশ

পরবর্তী ধাপে quran-text বিশ্লেষণের জন্য Markdown-এ অতিরিক্ত নিচের তথ্যগুলোও সংগ্রহ করা ভালো হবে:

- File SHA256
- Total Surah Count
- Total Ayah Count
- Encoding Detection
- Sample Line Format Explanation
- SQL/XML/TXT ফরম্যাটের পার্থক্য

এগুলো থাকলে পরে UQNS Enhancement Request তৈরির সময় পুরো data/quran-text structure একজন ডেভেলপারকে এক ফাইলেই বোঝানো যাবে।


