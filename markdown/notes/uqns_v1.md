এই ক্ষেত্রেও আমি আগের মতো একই নীতি অনুসরণ করবো:

> **UQNS V1 Preservation & Architecture Snapshot**

কারণ `src/test/uqns-v1/` এখন আপনার জন্য শুধু কিছু পুরোনো ফাইলের কপি নয়, বরং UQNS-এর একটি ঐতিহাসিক রেফারেন্স ইমপ্লিমেন্টেশন।

---

# স্ক্রিপ্টের নাম

আমি নাম দিতাম:

```text
analyze_uqns_v1_snapshot.py
```

এবং সংরক্ষণ করতাম:

```text
~/source/repo/uqns/tools/dataset-analysis/
```

চূড়ান্ত কাঠামো:

```text
tools/dataset-analysis/
├── analyze_branding_assets.py
├── analyze_quran_fonts.py
├── analyze_quran_metadata.py
├── analyze_quran_pages.py
├── analyze_quran_text.py
├── analyze_quran_translations.py
├── analyze_uqns_v1_snapshot.py
└── generate_all_reports.py
```

---

# স্ক্রিপ্টের লক্ষ্য

এটি:

✅ Tree তৈরি করবে

✅ HTML Full Content

✅ CSS Full Content

✅ JS Full Content

✅ README Full Content

✅ manifest/webmanifest Full Content

✅ robots.txt Full Content

✅ sitemap.xml Full Content

✅ sw.js Full Content

✅ image/font asset metadata

✅ SHA256

✅ Statistics

✅ Architecture Notes

---

# পূর্ণ স্ক্রিপ্ট

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from pathlib import Path
from datetime import datetime
import hashlib

SOURCE_DIR = (
    Path.home()
    / "source/repo/uqns/src/test/uqns-v1"
)

OUTPUT_DIR = (
    Path.home()
    / "source/repo/mjportal/markdown/notes/uqns"
)

OUTPUT_FILE = (
    OUTPUT_DIR
    / "uqns-v1-snapshot.md"
)


# -----------------------------------------
# SHA256
# -----------------------------------------

def sha256sum(filepath):

    h = hashlib.sha256()

    with open(filepath, "rb") as f:

        while True:

            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# -----------------------------------------
# TREE
# -----------------------------------------

def build_tree(root, prefix=""):

    lines = []

    entries = sorted(
        root.iterdir(),
        key=lambda p: (p.is_file(), p.name.lower())
    )

    for i, entry in enumerate(entries):

        connector = (
            "└── "
            if i == len(entries)-1
            else "├── "
        )

        lines.append(
            prefix + connector + entry.name
        )

        if entry.is_dir():

            extension = (
                "    "
                if i == len(entries)-1
                else "│   "
            )

            lines.extend(
                build_tree(
                    entry,
                    prefix + extension
                )
            )

    return lines


# -----------------------------------------
# PURPOSE
# -----------------------------------------

PURPOSE_MAP = {

    ".html":
        "HTML page",

    ".css":
        "CSS styling",

    ".js":
        "JavaScript functionality",

    ".webmanifest":
        "PWA manifest",

    ".xml":
        "XML configuration",

    ".txt":
        "Text configuration",

    ".md":
        "Documentation",

    ".woff2":
        "Web font",

    ".png":
        "Image asset",

    ".svg":
        "Vector asset",

    ".ico":
        "Favicon"
}


# -----------------------------------------
# READ
# -----------------------------------------

def read_text(filepath):

    try:

        return filepath.read_text(
            encoding="utf-8",
            errors="replace"
        )

    except Exception as e:

        return f"ERROR: {e}"


# -----------------------------------------
# TEXT CHECK
# -----------------------------------------

TEXT_EXTENSIONS = {
    ".html",
    ".css",
    ".js",
    ".md",
    ".txt",
    ".xml",
    ".webmanifest"
}


# -----------------------------------------
# MAIN
# -----------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    files = sorted(
        [
            f for f in SOURCE_DIR.rglob("*")
            if f.is_file()
        ]
    )

    total_size = sum(
        f.stat().st_size
        for f in files
    )

    with open(
        OUTPUT_FILE,
        "w",
        encoding="utf-8"
    ) as md:

        md.write(
            "# UQNS V1 Snapshot\n\n"
        )

        md.write(
            f"Generated: {datetime.now()}\n\n"
        )

        md.write(
            "## Purpose\n\n"
        )

        md.write(
            "Complete archival snapshot of "
            "the original UQNS V1 implementation.\n\n"
        )

        md.write(
            "This document preserves the "
            "structure, source code and assets "
            "for historical reference, future "
            "migration and architecture review.\n\n"
        )

        # ---------------------------------

        md.write(
            "## Source Directory\n\n"
        )

        md.write(
            f"`{SOURCE_DIR}`\n\n"
        )

        # ---------------------------------

        md.write(
            "## Directory Tree\n\n"
        )

        md.write(
            "```text\n"
        )

        md.write(
            "uqns-v1\n"
        )

        for line in build_tree(
            SOURCE_DIR
        ):

            md.write(
                line + "\n"
            )

        md.write(
            "```\n\n"
        )

        md.write(
            "---\n\n"
        )

        # ---------------------------------

        md.write(
            "# File Inventory\n\n"
        )

        for file in files:

            ext = (
                file.suffix.lower()
            )

            purpose = PURPOSE_MAP.get(
                ext,
                "Asset"
            )

            size_kb = (
                file.stat().st_size
                / 1024
            )

            sha = sha256sum(file)

            rel = file.relative_to(
                SOURCE_DIR
            )

            md.write(
                f"## {rel}\n\n"
            )

            md.write(
                f"**Purpose:** {purpose}\n\n"
            )

            md.write(
                "### Metadata\n\n"
            )

            md.write(
                f"- Filename: `{file.name}`\n"
            )

            md.write(
                f"- Extension: `{ext}`\n"
            )

            md.write(
                f"- Size: `{size_kb:.2f} KB`\n"
            )

            md.write(
                f"- SHA256: `{sha}`\n\n"
            )

            if ext in TEXT_EXTENSIONS:

                md.write(
                    "### Full Content\n\n"
                )

                if ext == ".py":

                    lang = "python"

                elif ext == ".js":

                    lang = "javascript"

                elif ext == ".css":

                    lang = "css"

                elif ext == ".html":

                    lang = "html"

                elif ext in (
                    ".xml",
                    ".webmanifest",
                ):

                    lang = "xml"

                elif ext == ".md":

                    lang = "markdown"

                else:

                    lang = "text"

                md.write(
                    f"```{lang}\n"
                )

                md.write(
                    read_text(file)
                )

                md.write(
                    "\n```\n\n"
                )

            md.write(
                "---\n\n"
            )

        # ---------------------------------

        md.write(
            "# Statistics\n\n"
        )

        md.write(
            f"- Total Files: {len(files)}\n"
        )

        md.write(
            f"- Total Size: "
            f"{total_size/1024/1024:.2f} MB\n"
        )

        md.write(
            "- Snapshot Type: Historical Application Archive\n"
        )

        md.write(
            "- Scope: UQNS V1\n"
        )

        md.write(
            "- Preservation Goal: Long-Term Reference\n\n"
        )

        # ---------------------------------

        md.write(
            "# Architecture Notes\n\n"
        )

        md.write(
            "- Includes HTML pages.\n"
        )

        md.write(
            "- Includes CSS stylesheets.\n"
        )

        md.write(
            "- Includes JavaScript modules.\n"
        )

        md.write(
            "- Includes branding assets.\n"
        )

        md.write(
            "- Includes PWA configuration.\n"
        )

        md.write(
            "- Includes offline service worker.\n"
        )

        md.write(
            "- Suitable for migration analysis.\n"
        )

    print(
        f"\nCreated:\n{OUTPUT_FILE}\n"
    )


if __name__ == "__main__":
    main()
```

### আউটপুট

এটি তৈরি করবে:

```text
~/source/repo/mjportal/markdown/notes/uqns/
└── uqns-v1-snapshot.md
```

যেখানে থাকবে:

- সম্পূর্ণ Tree
- সমস্ত HTML-এর পূর্ণ Source
- সমস্ত CSS-এর পূর্ণ Source
- সমস্ত JS-এর পূর্ণ Source
- README.md-এর পূর্ণ Content
- manifest/webmanifest-এর পূর্ণ Content
- robots.txt
- sitemap.xml
- sw.js
- PNG/SVG/WOFF2/ICO Asset Metadata
- SHA256
- Architecture Summary

এটি মূলত UQNS V1-এর একটি পূর্ণাঙ্গ সংরক্ষণযোগ্য Knowledge Archive হিসেবে কাজ করবে।
