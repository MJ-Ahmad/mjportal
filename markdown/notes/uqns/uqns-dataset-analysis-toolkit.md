# UQNS Dataset Analysis Toolkit Snapshot

Generated: 2026-11-29 13:37:28.998592

## Purpose

This document preserves the complete state of the Dataset Analysis Toolkit at the time of generation. It is intended for long-term archive, review, onboarding, maintenance and enhancement planning.

## Source Directory

`/root/source/repo/uqns/tools/dataset-analysis`

## Directory Tree

```text
dataset-analysis
├── analyze_branding_assets.py
├── analyze_quran_fonts.py
├── analyze_quran_metadata.py
├── analyze_quran_pages.py
├── analyze_quran_text.py
├── analyze_quran_translations.py
├── generate_all_reports.py
└── generate_dataset_analysis_toolkit_snapshot.py
```

# File Inventory

## analyze_branding_assets.py

**Purpose:** Analyzes branding, design assets, logos and documentation resources.

### Metadata

- Filename: `analyze_branding_assets.py`
- Size: `9.58 KB`
- Lines: `513`
- SHA256: `04d8147931fa7f4860589da113e583c7545f5018bd175c75d7c0de6e2891c2d0`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from pathlib import Path
from datetime import datetime
import hashlib

SOURCE_DIR = (
    Path.home()
    / "source/repo/uqns/data/assets"
)

OUTPUT_DIR = (
    Path.home()
    / "source/repo/mjportal/markdown/notes/2026.11.29"
)

OUTPUT_FILE = (
    OUTPUT_DIR
    / "uqns-assets-analysis.md"
)

HEAD_LINES = 60
TAIL_LINES = 40


# --------------------------------------------------
# SHA256
# --------------------------------------------------

def sha256sum(filepath):

    h = hashlib.sha256()

    with open(filepath, "rb") as f:

        while True:

            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# --------------------------------------------------
# Tree Builder
# --------------------------------------------------

def build_tree(root, prefix=""):

    lines = []

    items = sorted(
        root.iterdir(),
        key=lambda p: (p.is_file(), p.name.lower())
    )

    for i, item in enumerate(items):

        connector = (
            "└── "
            if i == len(items)-1
            else "├── "
        )

        lines.append(
            prefix + connector + item.name
        )

        if item.is_dir():

            extension = (
                "    "
                if i == len(items)-1
                else "│   "
            )

            lines.extend(
                build_tree(
                    item,
                    prefix + extension
                )
            )

    return lines


# --------------------------------------------------
# Text Reader
# --------------------------------------------------

def read_text_file(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:

            return f.read()

    except Exception as e:

        return f"ERROR: {e}"


# --------------------------------------------------
# Script Analysis
# --------------------------------------------------

def read_head_tail(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:

            lines = f.readlines()

        return (
            "".join(lines[:HEAD_LINES]),
            "".join(lines[-TAIL_LINES:])
        )

    except Exception as e:

        return (
            f"ERROR: {e}",
            ""
        )


# --------------------------------------------------
# Asset Metadata
# --------------------------------------------------

def asset_metadata(filepath):

    return {
        "path": str(filepath),
        "size_mb":
            filepath.stat().st_size
            / 1024
            / 1024,
        "sha256":
            sha256sum(filepath),
        "extension":
            filepath.suffix.lower()
    }


# --------------------------------------------------
# Main
# --------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    branding_dir = (
        SOURCE_DIR
        / "branding"
        / "logos"
    )

    guideline_dir = (
        branding_dir
        / "brand-guidelines"
    )

    manifest_dir = (
        branding_dir
        / "manifest"
    )

    script_dir = (
        branding_dir
        / "script"
    )

    all_files = list(
        branding_dir.rglob("*")
    )

    real_files = [
        f for f in all_files
        if f.is_file()
    ]

    total_size = sum(
        f.stat().st_size
        for f in real_files
    )

    with open(
        OUTPUT_FILE,
        "w",
        encoding="utf-8"
    ) as md:

        # --------------------------------------
        # Header
        # --------------------------------------

        md.write(
            "# UQNS Branding Asset Analysis\n\n"
        )

        md.write(
            f"Generated: {datetime.now()}\n\n"
        )

        md.write(
            "## Purpose\n\n"
        )

        md.write(
            "Documentation of UQNS Branding "
            "System, Design Assets, Brand "
            "Guidelines, PWA Assets and "
            "Asset Generation Pipeline.\n\n"
        )

        # --------------------------------------
        # Tree
        # --------------------------------------

        md.write(
            "## Directory Tree\n\n"
        )

        md.write(
            "```text\n"
        )

        md.write(
            "assets\n"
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

        md.write("---\n\n")

        # --------------------------------------
        # Category Summary
        # --------------------------------------

        categories = sorted(
            [
                p.name
                for p in branding_dir.iterdir()
                if p.is_dir()
            ]
        )

        md.write(
            "## Asset Categories\n\n"
        )

        for cat in categories:

            md.write(
                f"- {cat}\n"
            )

        md.write("\n---\n\n")

        # --------------------------------------
        # Brand Guidelines
        # --------------------------------------

        md.write(
            "# Brand Guidelines\n\n"
        )

        for file in sorted(
            guideline_dir.glob("*")
        ):

            md.write(
                f"## {file.name}\n\n"
            )

            md.write(
                "```text\n"
            )

            md.write(
                read_text_file(file)
            )

            md.write(
                "\n```\n\n"
            )

        md.write("---\n\n")

        # --------------------------------------
        # Manifest Files
        # --------------------------------------

        md.write(
            "# PWA / Manifest Files\n\n"
        )

        for file in sorted(
            manifest_dir.glob("*")
        ):

            md.write(
                f"## {file.name}\n\n"
            )

            md.write(
                "```text\n"
            )

            md.write(
                read_text_file(file)
            )

            md.write(
                "\n```\n\n"
            )

        md.write("---\n\n")

        # --------------------------------------
        # Scripts
        # --------------------------------------

        md.write(
            "# Asset Generation Scripts\n\n"
        )

        for script in sorted(
            script_dir.glob("*.sh")
        ):

            head, tail = (
                read_head_tail(script)
            )

            md.write(
                f"## {script.name}\n\n"
            )

            md.write(
                "### First 60 Lines\n\n"
            )

            md.write(
                "```bash\n"
            )

            md.write(head)

            md.write(
                "\n```\n\n"
            )

            md.write(
                f"### Last {TAIL_LINES} Lines\n\n"
            )

            md.write(
                "```bash\n"
            )

            md.write(tail)

            md.write(
                "\n```\n\n"
            )

        md.write("---\n\n")

        # --------------------------------------
        # Binary / Design Assets
        # --------------------------------------

        md.write(
            "# Design Asset Metadata\n\n"
        )

        excluded_dirs = {
            guideline_dir,
            manifest_dir,
            script_dir
        }

        for file in sorted(real_files):

            if (
                file.parent in excluded_dirs
            ):
                continue

            info = asset_metadata(
                file
            )

            md.write(
                f"## {file.relative_to(SOURCE_DIR)}\n\n"
            )

            md.write(
                f"- Extension: "
                f"`{info['extension']}`\n"
            )

            md.write(
                f"- Size: "
                f"`{info['size_mb']:.2f} MB`\n"
            )

            md.write(
                f"- SHA256: "
                f"`{info['sha256']}`\n\n"
            )

        md.write("---\n\n")

        # --------------------------------------
        # Statistics
        # --------------------------------------

        md.write(
            "# Dataset Statistics\n\n"
        )

        md.write(
            f"- Total Files: "
            f"{len(real_files)}\n"
        )

        md.write(
            f"- Total Directories: "
            f"{len([d for d in SOURCE_DIR.rglob('*') if d.is_dir()])}\n"
        )

        md.write(
            f"- Total Size: "
            f"{total_size/1024/1024:.2f} MB\n\n"
        )

        # --------------------------------------
        # Enhancement Notes
        # --------------------------------------

        md.write(
            "# Enhancement-Oriented Notes\n\n"
        )

        md.write(
            "- Branding assets are centrally organized.\n"
        )

        md.write(
            "- SVG source assets exist for scalable rendering.\n"
        )

        md.write(
            "- Automated asset generation pipeline exists.\n"
        )

        md.write(
            "- PWA deployment assets are available.\n"
        )

        md.write(
            "- Social media distribution assets are available.\n"
        )

        md.write(
            "- Design source files (.ai/.eps/.fig/.pdf) are preserved.\n"
        )

        md.write(
            "- Dataset suitable for contributor onboarding.\n"
        )

    print(
        f"\nCreated:\n{OUTPUT_FILE}\n"
    )


if __name__ == "__main__":
    main()

```

---

## analyze_quran_fonts.py

**Purpose:** Analyzes Quran font assets, typography metadata and font inventory.

### Metadata

- Filename: `analyze_quran_fonts.py`
- Size: `7.76 KB`
- Lines: `417`
- SHA256: `b3ada89d2e3c21e3c72a9c7d077fc7811f4a83975bbd23443c75bb1198bf2264`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from pathlib import Path
from collections import Counter
from datetime import datetime
from fontTools.ttLib import TTFont
import hashlib

SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-font"

OUTPUT_DIR = (
    Path.home()
    / "source/repo/mjportal/markdown/notes/2026.11.29"
)

OUTPUT_FILE = (
    OUTPUT_DIR
    / "uqns-quran-font-analysis.md"
)


# --------------------------------------------------
# utils
# --------------------------------------------------

def sha256sum(filepath):

    h = hashlib.sha256()

    with open(filepath, "rb") as f:

        while True:

            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# --------------------------------------------------
# tree
# --------------------------------------------------

def build_tree(root, prefix=""):

    output = []

    entries = sorted(
        root.iterdir(),
        key=lambda p: (p.is_file(), p.name.lower())
    )

    for i, entry in enumerate(entries):

        connector = (
            "└── "
            if i == len(entries) - 1
            else "├── "
        )

        output.append(
            prefix + connector + entry.name
        )

        if entry.is_dir():

            extension = (
                "    "
                if i == len(entries) - 1
                else "│   "
            )

            output.extend(
                build_tree(
                    entry,
                    prefix + extension
                )
            )

    return output


# --------------------------------------------------
# font metadata
# --------------------------------------------------

def get_name_record(font, name_id):

    try:

        names = font["name"].names

        for rec in names:

            if rec.nameID == name_id:

                try:
                    return rec.toUnicode()

                except Exception:
                    pass

    except Exception:
        pass

    return "N/A"


# --------------------------------------------------
# analyze font
# --------------------------------------------------

def analyze_font(font_path):

    data = {
        "family": "N/A",
        "subfamily": "N/A",
        "full_name": "N/A",
        "version": "N/A",
        "copyright": "N/A",
        "designer": "N/A",
        "tables": [],
        "glyphs": "N/A",
    }

    try:

        font = TTFont(
            str(font_path),
            lazy=True
        )

        data["family"] = get_name_record(
            font, 1
        )

        data["subfamily"] = get_name_record(
            font, 2
        )

        data["full_name"] = get_name_record(
            font, 4
        )

        data["version"] = get_name_record(
            font, 5
        )

        data["copyright"] = get_name_record(
            font, 0
        )

        data["designer"] = get_name_record(
            font, 9
        )

        data["tables"] = sorted(
            font.keys()
        )

        try:
            data["glyphs"] = len(
                font.getGlyphOrder()
            )
        except Exception:
            pass

        font.close()

    except Exception as e:

        data["error"] = str(e)

    return data


# --------------------------------------------------
# main
# --------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    files = sorted([
        p
        for p in SOURCE_DIR.rglob("*")
        if p.is_file()
    ])

    total_size = 0

    extension_counter = Counter()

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
            f"Source: `{SOURCE_DIR}`\n\n"
        )

        # --------------------------------------
        # tree
        # --------------------------------------

        md.write(
            "## Directory Tree\n\n"
        )

        md.write(
            "```text\n"
        )

        md.write(
            "quran-font\n"
        )

        for line in build_tree(SOURCE_DIR):

            md.write(
                line + "\n"
            )

        md.write(
            "```\n\n"
        )

        md.write(
            "---\n\n"
        )

        # --------------------------------------
        # font files
        # --------------------------------------

        for idx, file in enumerate(
            files,
            start=1
        ):

            size_mb = (
                file.stat().st_size
                / 1024
                / 1024
            )

            total_size += (
                file.stat().st_size
            )

            extension_counter[
                file.suffix.lower()
            ] += 1

            sha = sha256sum(file)

            metadata = analyze_font(file)

            relative = file.relative_to(
                SOURCE_DIR
            )

            md.write(
                f"# {idx}. {relative}\n\n"
            )

            md.write(
                "## File Information\n\n"
            )

            md.write(
                f"- Filename: `{file.name}`\n"
            )

            md.write(
                f"- Extension: `{file.suffix}`\n"
            )

            md.write(
                f"- Size: `{size_mb:.2f} MB`\n"
            )

            md.write(
                f"- SHA256: `{sha}`\n\n"
            )

            md.write(
                "## Font Metadata\n\n"
            )

            md.write(
                f"- Family: `{metadata['family']}`\n"
            )

            md.write(
                f"- Subfamily: `{metadata['subfamily']}`\n"
            )

            md.write(
                f"- Full Name: `{metadata['full_name']}`\n"
            )

            md.write(
                f"- Version: `{metadata['version']}`\n"
            )

            md.write(
                f"- Designer: `{metadata['designer']}`\n"
            )

            md.write(
                f"- Glyph Count: `{metadata['glyphs']}`\n"
            )

            md.write(
                f"- Copyright: `{metadata['copyright']}`\n\n"
            )

            md.write(
                "## OpenType Tables\n\n"
            )

            md.write(
                "```text\n"
            )

            for table in metadata["tables"]:

                md.write(
                    f"{table}\n"
                )

            md.write(
                "```\n\n"
            )

            md.write(
                "---\n\n"
            )

        # --------------------------------------
        # statistics
        # --------------------------------------

        md.write(
            "# Dataset Statistics\n\n"
        )

        md.write(
            f"- Total Font Files: {len(files)}\n"
        )

        md.write(
            f"- Total Size: "
            f"{total_size/1024/1024:.2f} MB\n\n"
        )

        md.write(
            "## Extension Distribution\n\n"
        )

        for ext, count in sorted(
            extension_counter.items()
        ):

            md.write(
                f"- {ext}: {count}\n"
            )

        md.write("\n")

        md.write(
            "# Notes\n\n"
        )

        md.write(
            "- Dataset contains Quranic script fonts.\n"
        )

        md.write(
            "- Includes Uthmani, Indopak and decorative assets.\n"
        )

        md.write(
            "- Metadata extracted directly from font files.\n"
        )

        md.write(
            "- Suitable for enhancement documentation and architecture review.\n"
        )

    print(
        f"\nCreated:\n{OUTPUT_FILE}\n"
    )


if __name__ == "__main__":
    main()

```

---

## analyze_quran_metadata.py

**Purpose:** Analyzes metadata structures used throughout the Quran dataset.

### Metadata

- Filename: `analyze_quran_metadata.py`
- Size: `8.18 KB`
- Lines: `420`
- SHA256: `10ee8ea460f290c4aee99bc52e159d0a4d839ebff1b7770b396e02b2f1c3d707`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
UQNS Quran Text Dataset Analyzer

Generates a comprehensive markdown report for:
~/source/repo/uqns/data/quran-metadata

Output:
~/source/repo/mjportal/markdown/notes/
"""

from pathlib import Path
from datetime import datetime
from collections import Counter
import hashlib
import os

SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-metadata"
OUTPUT_DIR = Path.home() / "source/repo/mjportal/markdown/notes"

HEAD_LINES = 150
TAIL_LINES = 100


# --------------------------------------------------
# Tree Builder
# --------------------------------------------------

def build_tree(root, prefix=""):
    output = []

    entries = sorted(
        root.iterdir(),
        key=lambda x: (x.is_file(), x.name.lower())
    )

    for i, entry in enumerate(entries):
        connector = "└── " if i == len(entries) - 1 else "├── "

        output.append(prefix + connector + entry.name)

        if entry.is_dir():
            extension = "    " if i == len(entries) - 1 else "│   "
            output.extend(
                build_tree(entry, prefix + extension)
            )

    return output


# --------------------------------------------------
# SHA256
# --------------------------------------------------

def sha256sum(filepath):
    h = hashlib.sha256()

    with open(filepath, "rb") as f:
        while True:
            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# --------------------------------------------------
# Read head/tail
# --------------------------------------------------

def read_file_parts(filepath):

    try:
        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:
            lines = f.readlines()

        return {
            "head": "".join(lines[:HEAD_LINES]),
            "tail": "".join(lines[-TAIL_LINES:]),
            "line_count": len(lines)
        }

    except Exception as e:

        return {
            "head": f"ERROR: {e}",
            "tail": "",
            "line_count": 0
        }


# --------------------------------------------------
# Format Detector
# --------------------------------------------------

def detect_format(filepath):

    ext = filepath.suffix.lower()

    if ext == ".sql":
        return "SQL Dump"

    if ext == ".xml":
        return "XML"

    if ext == ".txt":
        return "Plain Text"

    return "Unknown"


# --------------------------------------------------
# Sample Line Analysis
# --------------------------------------------------

def sample_line(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:

            for line in f:

                line = line.strip()

                if line:
                    return line[:300]

    except Exception:
        pass

    return "N/A"


# --------------------------------------------------
# Main
# --------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    report_file = (
        OUTPUT_DIR /
        "uqns_quran-metadata_analysis.md"
    )

    files = sorted([
        p for p in SOURCE_DIR.rglob("*")
        if p.is_file()
    ])

    format_counter = Counter()

    total_size = 0

    with open(
        report_file,
        "w",
        encoding="utf-8"
    ) as md:

        md.write(
            "# UQNS Quran Text Dataset Analysis\n\n"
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

        # --------------------------------------
        # TREE
        # --------------------------------------

        md.write(
            "## Directory Tree\n\n"
        )

        md.write("```text\n")
        md.write("quran-text\n")

        for line in build_tree(SOURCE_DIR):
            md.write(line + "\n")

        md.write("```\n\n")

        # --------------------------------------
        # DATASET SUMMARY
        # --------------------------------------

        md.write(
            "## Dataset Summary\n\n"
        )

        md.write(
            f"- Total Files: {len(files)}\n"
        )

        md.write(
            f"- Total Directories: "
            f"{len([x for x in SOURCE_DIR.rglob('*') if x.is_dir()])}\n\n"
        )

        md.write(
            "---\n\n"
        )

        # --------------------------------------
        # FILE ANALYSIS
        # --------------------------------------

        for idx, file_path in enumerate(files, start=1):

            relative = file_path.relative_to(
                SOURCE_DIR
            )

            size_bytes = file_path.stat().st_size
            total_size += size_bytes

            size_mb = (
                size_bytes / 1024 / 1024
            )

            format_name = detect_format(
                file_path
            )

            format_counter[
                format_name
            ] += 1

            parts = read_file_parts(
                file_path
            )

            sha = sha256sum(
                file_path
            )

            sample = sample_line(
                file_path
            )

            md.write(
                f"# {idx}. {relative}\n\n"
            )

            md.write(
                "## Metadata\n\n"
            )

            md.write(
                f"- File Name: `{file_path.name}`\n"
            )

            md.write(
                f"- Relative Path: `{relative}`\n"
            )

            md.write(
                f"- File Type: `{format_name}`\n"
            )

            md.write(
                f"- Size: `{size_mb:.2f} MB`\n"
            )

            md.write(
                f"- Line Count: `{parts['line_count']}`\n"
            )

            md.write(
                "- Encoding: `UTF-8 (assumed)`\n"
            )

            md.write(
                f"- SHA256: `{sha}`\n\n"
            )

            md.write(
                "## Sample Structure\n\n"
            )

            md.write(
                "```text\n"
            )

            md.write(
                sample + "\n"
            )

            md.write(
                "```\n\n"
            )

            md.write(
                 f"## First {HEAD_LINES} Lines\n\n"
            )

            md.write(
                "```\n"
            )

            md.write(
                parts["head"].strip()
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                f"## Last {TAIL_LINES} Lines\n\n"
            )

            md.write(
                "```\n"
            )

            md.write(
                parts["tail"].strip()
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                "---\n\n"
            )

        # --------------------------------------
        # FINAL SUMMARY
        # --------------------------------------

        md.write(
            "# Final Statistics\n\n"
        )

        md.write(
            f"- Total Files Analyzed: {len(files)}\n"
        )

        md.write(
            f"- Total Dataset Size: "
            f"{total_size / 1024 / 1024:.2f} MB\n\n"
        )

        md.write(
            "## File Type Distribution\n\n"
        )

        for fmt, count in sorted(
            format_counter.items()
        ):

            md.write(
                f"- {fmt}: {count}\n"
            )

        md.write("\n")

        md.write(
            "# Notes For Enhancement Request\n\n"
        )

        md.write(
            "- Dataset structure documented.\n"
        )

        md.write(
            "- File formats documented.\n"
        )

        md.write(
            "- Representative content samples included.\n"
        )

        md.write(
            "- Integrity hashes recorded.\n"
        )

        md.write(
            "- Ready for architecture review and enhancement planning.\n"
        )

    print(
        f"\nReport generated:\n{report_file}\n"
    )


if __name__ == "__main__":
    main()

```

---

## analyze_quran_pages.py

**Purpose:** Analyzes page-based Mushaf datasets including AI, PDF and PNG assets.

### Metadata

- Filename: `analyze_quran_pages.py`
- Size: `7.97 KB`
- Lines: `440`
- SHA256: `7bcf347d977c812f3d18f3c636cf0a7d6ec2798bed1fec109e13cf9133c89d51`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from pathlib import Path
from datetime import datetime
import hashlib

try:
    from PIL import Image
    PIL_AVAILABLE = True
except ImportError:
    PIL_AVAILABLE = False


SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-pages"

OUTPUT_DIR = (
    Path.home()
    / "source/repo/mjportal/markdown/notes/2026.11.29"
)

OUTPUT_FILE = (
    OUTPUT_DIR
    / "uqns-quran-pages-analysis.md"
)

SAMPLE_PAGES = [
    "001",
    "002",
    "003",
    "302",
    "303",
    "304",
    "602",
    "603",
    "604",
]


# --------------------------------------------------
# utils
# --------------------------------------------------

def sha256sum(filepath):

    h = hashlib.sha256()

    with open(filepath, "rb") as f:

        while True:

            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# --------------------------------------------------
# tree
# --------------------------------------------------

def build_tree(root, prefix=""):

    lines = []

    entries = sorted(
        root.iterdir(),
        key=lambda p: (p.is_file(), p.name.lower())
    )

    for i, entry in enumerate(entries):

        connector = (
            "└── "
            if i == len(entries) - 1
            else "├── "
        )

        lines.append(
            prefix + connector + entry.name
        )

        if entry.is_dir():

            extension = (
                "    "
                if i == len(entries) - 1
                else "│   "
            )

            lines.extend(
                build_tree(
                    entry,
                    prefix + extension
                )
            )

    return lines


# --------------------------------------------------
# png info
# --------------------------------------------------

def get_png_info(filepath):

    if not PIL_AVAILABLE:
        return "Unknown"

    try:

        with Image.open(filepath) as img:

            return f"{img.width} × {img.height}"

    except Exception:

        return "Unknown"


# --------------------------------------------------
# sample files
# --------------------------------------------------

def locate_sample(page_no):

    result = {}

    formats = {
        "AI": (
            SOURCE_DIR
            / "quran-pages.ai"
            / f"{page_no}___Hafs39__DM.ai"
        ),
        "PDF": (
            SOURCE_DIR
            / "quran-pages.pdf"
            / f"{page_no}___Hafs39__DM.pdf"
        ),
        "PNG": (
            SOURCE_DIR
            / "quran-pages.png"
            / f"{page_no}___Hafs39__DM.png"
        ),
    }

    return formats


# --------------------------------------------------
# main
# --------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    ai_dir = SOURCE_DIR / "quran-pages.ai"
    pdf_dir = SOURCE_DIR / "quran-pages.pdf"
    png_dir = SOURCE_DIR / "quran-pages.png"

    ai_files = list(ai_dir.glob("*.ai"))
    pdf_files = list(pdf_dir.glob("*.pdf"))
    png_files = list(png_dir.glob("*.png"))

    total_size = 0

    for f in (
        ai_files
        + pdf_files
        + png_files
    ):
        total_size += f.stat().st_size

    with open(
        OUTPUT_FILE,
        "w",
        encoding="utf-8"
    ) as md:

        md.write(
            "# UQNS Quran Pages Dataset Analysis\n\n"
        )

        md.write(
            f"Generated: {datetime.now()}\n\n"
        )

        md.write(
            "## Purpose\n\n"
        )

        md.write(
            "This dataset contains page-based Mushaf assets "
            "for all 604 pages of the Quran.\n\n"
        )

        md.write(
            "- Adobe Illustrator (.ai)\n"
        )

        md.write(
            "- PDF (.pdf)\n"
        )

        md.write(
            "- PNG (.png)\n\n"
        )

        md.write(
            "---\n\n"
        )

        # -----------------------------------------

        md.write(
            "## Directory Structure\n\n"
        )

        md.write(
            "```text\n"
        )

        md.write(
            "quran-pages\n"
        )

        for line in build_tree(SOURCE_DIR):

            md.write(line + "\n")

        md.write(
            "```\n\n"
        )

        md.write(
            "---\n\n"
        )

        # -----------------------------------------

        md.write(
            "## Naming Convention\n\n"
        )

        md.write(
            "Example:\n\n"
        )

        md.write(
            "```text\n"
        )

        md.write(
            "001___Hafs39__DM.ai\n"
        )

        md.write(
            "001___Hafs39__DM.pdf\n"
        )

        md.write(
            "001___Hafs39__DM.png\n"
        )

        md.write(
            "```\n\n"
        )

        md.write(
            "Pattern:\n\n"
        )

        md.write(
            "```text\n"
        )

        md.write(
            "{PAGE_NO}___{MUSHAF_VERSION}__{SOURCE}.{EXT}\n"
        )

        md.write(
            "```\n\n"
        )

        md.write(
            "---\n\n"
        )

        # -----------------------------------------

        md.write(
            "## Consistency Verification\n\n"
        )

        md.write(
            f"- AI Files: {len(ai_files)}\n"
        )

        md.write(
            f"- PDF Files: {len(pdf_files)}\n"
        )

        md.write(
            f"- PNG Files: {len(png_files)}\n\n"
        )

        ok = (
            len(ai_files)
            == len(pdf_files)
            == len(png_files)
        )

        md.write(
            f"- Consistency Status: "
            f"{'PASS' if ok else 'CHECK REQUIRED'}\n\n"
        )

        md.write(
            "---\n\n"
        )

        # -----------------------------------------

        md.write(
            "# Sample Page Analysis\n\n"
        )

        for page in SAMPLE_PAGES:

            md.write(
                f"## Page {page}\n\n"
            )

            samples = locate_sample(page)

            for typ, file in samples.items():

                if not file.exists():
                    continue

                size_mb = (
                    file.stat().st_size
                    / 1024
                    / 1024
                )

                md.write(
                    f"### {typ}\n\n"
                )

                md.write(
                    f"- File: `{file.name}`\n"
                )

                md.write(
                    f"- Size: `{size_mb:.2f} MB`\n"
                )

                md.write(
                    f"- SHA256: `{sha256sum(file)}`\n"
                )

                if typ == "PNG":

                    md.write(
                        f"- Dimensions: "
                        f"`{get_png_info(file)}`\n"
                    )

                md.write("\n")

            md.write(
                "---\n\n"
            )

        # -----------------------------------------

        md.write(
            "# Dataset Statistics\n\n"
        )

        md.write(
            f"- Total Pages: 604\n"
        )

        md.write(
            f"- Total Assets: "
            f"{len(ai_files)+len(pdf_files)+len(png_files)}\n"
        )

        md.write(
            f"- Combined Size: "
            f"{total_size/1024/1024/1024:.2f} GB\n\n"
        )

        # -----------------------------------------

        md.write(
            "# Enhancement-Oriented Notes\n\n"
        )

        md.write(
            "- Suitable for Mushaf Viewer.\n"
        )

        md.write(
            "- Suitable for Page Navigation.\n"
        )

        md.write(
            "- Suitable for Thumbnail Generation.\n"
        )

        md.write(
            "- Suitable for OCR Projects.\n"
        )

        md.write(
            "- Suitable for Verse Mapping Systems.\n"
        )

        md.write(
            "- Suitable for Print-Ready Rendering.\n"
        )

    print(
        f"\nCreated:\n{OUTPUT_FILE}\n"
    )


if __name__ == "__main__":
    main()

```

---

## analyze_quran_text.py

**Purpose:** Analyzes Quran text datasets and generates structural documentation.

### Metadata

- Filename: `analyze_quran_text.py`
- Size: `8.18 KB`
- Lines: `420`
- SHA256: `10ee8ea460f290c4aee99bc52e159d0a4d839ebff1b7770b396e02b2f1c3d707`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
UQNS Quran Text Dataset Analyzer

Generates a comprehensive markdown report for:
~/source/repo/uqns/data/quran-metadata

Output:
~/source/repo/mjportal/markdown/notes/
"""

from pathlib import Path
from datetime import datetime
from collections import Counter
import hashlib
import os

SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-metadata"
OUTPUT_DIR = Path.home() / "source/repo/mjportal/markdown/notes"

HEAD_LINES = 150
TAIL_LINES = 100


# --------------------------------------------------
# Tree Builder
# --------------------------------------------------

def build_tree(root, prefix=""):
    output = []

    entries = sorted(
        root.iterdir(),
        key=lambda x: (x.is_file(), x.name.lower())
    )

    for i, entry in enumerate(entries):
        connector = "└── " if i == len(entries) - 1 else "├── "

        output.append(prefix + connector + entry.name)

        if entry.is_dir():
            extension = "    " if i == len(entries) - 1 else "│   "
            output.extend(
                build_tree(entry, prefix + extension)
            )

    return output


# --------------------------------------------------
# SHA256
# --------------------------------------------------

def sha256sum(filepath):
    h = hashlib.sha256()

    with open(filepath, "rb") as f:
        while True:
            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# --------------------------------------------------
# Read head/tail
# --------------------------------------------------

def read_file_parts(filepath):

    try:
        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:
            lines = f.readlines()

        return {
            "head": "".join(lines[:HEAD_LINES]),
            "tail": "".join(lines[-TAIL_LINES:]),
            "line_count": len(lines)
        }

    except Exception as e:

        return {
            "head": f"ERROR: {e}",
            "tail": "",
            "line_count": 0
        }


# --------------------------------------------------
# Format Detector
# --------------------------------------------------

def detect_format(filepath):

    ext = filepath.suffix.lower()

    if ext == ".sql":
        return "SQL Dump"

    if ext == ".xml":
        return "XML"

    if ext == ".txt":
        return "Plain Text"

    return "Unknown"


# --------------------------------------------------
# Sample Line Analysis
# --------------------------------------------------

def sample_line(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:

            for line in f:

                line = line.strip()

                if line:
                    return line[:300]

    except Exception:
        pass

    return "N/A"


# --------------------------------------------------
# Main
# --------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    report_file = (
        OUTPUT_DIR /
        "uqns_quran-metadata_analysis.md"
    )

    files = sorted([
        p for p in SOURCE_DIR.rglob("*")
        if p.is_file()
    ])

    format_counter = Counter()

    total_size = 0

    with open(
        report_file,
        "w",
        encoding="utf-8"
    ) as md:

        md.write(
            "# UQNS Quran Text Dataset Analysis\n\n"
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

        # --------------------------------------
        # TREE
        # --------------------------------------

        md.write(
            "## Directory Tree\n\n"
        )

        md.write("```text\n")
        md.write("quran-text\n")

        for line in build_tree(SOURCE_DIR):
            md.write(line + "\n")

        md.write("```\n\n")

        # --------------------------------------
        # DATASET SUMMARY
        # --------------------------------------

        md.write(
            "## Dataset Summary\n\n"
        )

        md.write(
            f"- Total Files: {len(files)}\n"
        )

        md.write(
            f"- Total Directories: "
            f"{len([x for x in SOURCE_DIR.rglob('*') if x.is_dir()])}\n\n"
        )

        md.write(
            "---\n\n"
        )

        # --------------------------------------
        # FILE ANALYSIS
        # --------------------------------------

        for idx, file_path in enumerate(files, start=1):

            relative = file_path.relative_to(
                SOURCE_DIR
            )

            size_bytes = file_path.stat().st_size
            total_size += size_bytes

            size_mb = (
                size_bytes / 1024 / 1024
            )

            format_name = detect_format(
                file_path
            )

            format_counter[
                format_name
            ] += 1

            parts = read_file_parts(
                file_path
            )

            sha = sha256sum(
                file_path
            )

            sample = sample_line(
                file_path
            )

            md.write(
                f"# {idx}. {relative}\n\n"
            )

            md.write(
                "## Metadata\n\n"
            )

            md.write(
                f"- File Name: `{file_path.name}`\n"
            )

            md.write(
                f"- Relative Path: `{relative}`\n"
            )

            md.write(
                f"- File Type: `{format_name}`\n"
            )

            md.write(
                f"- Size: `{size_mb:.2f} MB`\n"
            )

            md.write(
                f"- Line Count: `{parts['line_count']}`\n"
            )

            md.write(
                "- Encoding: `UTF-8 (assumed)`\n"
            )

            md.write(
                f"- SHA256: `{sha}`\n\n"
            )

            md.write(
                "## Sample Structure\n\n"
            )

            md.write(
                "```text\n"
            )

            md.write(
                sample + "\n"
            )

            md.write(
                "```\n\n"
            )

            md.write(
                 f"## First {HEAD_LINES} Lines\n\n"
            )

            md.write(
                "```\n"
            )

            md.write(
                parts["head"].strip()
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                f"## Last {TAIL_LINES} Lines\n\n"
            )

            md.write(
                "```\n"
            )

            md.write(
                parts["tail"].strip()
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                "---\n\n"
            )

        # --------------------------------------
        # FINAL SUMMARY
        # --------------------------------------

        md.write(
            "# Final Statistics\n\n"
        )

        md.write(
            f"- Total Files Analyzed: {len(files)}\n"
        )

        md.write(
            f"- Total Dataset Size: "
            f"{total_size / 1024 / 1024:.2f} MB\n\n"
        )

        md.write(
            "## File Type Distribution\n\n"
        )

        for fmt, count in sorted(
            format_counter.items()
        ):

            md.write(
                f"- {fmt}: {count}\n"
            )

        md.write("\n")

        md.write(
            "# Notes For Enhancement Request\n\n"
        )

        md.write(
            "- Dataset structure documented.\n"
        )

        md.write(
            "- File formats documented.\n"
        )

        md.write(
            "- Representative content samples included.\n"
        )

        md.write(
            "- Integrity hashes recorded.\n"
        )

        md.write(
            "- Ready for architecture review and enhancement planning.\n"
        )

    print(
        f"\nReport generated:\n{report_file}\n"
    )


if __name__ == "__main__":
    main()

```

---

## analyze_quran_translations.py

**Purpose:** Analyzes Quran translation datasets across supported languages.

### Metadata

- Filename: `analyze_quran_translations.py`
- Size: `8.18 KB`
- Lines: `420`
- SHA256: `10ee8ea460f290c4aee99bc52e159d0a4d839ebff1b7770b396e02b2f1c3d707`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
UQNS Quran Text Dataset Analyzer

Generates a comprehensive markdown report for:
~/source/repo/uqns/data/quran-metadata

Output:
~/source/repo/mjportal/markdown/notes/
"""

from pathlib import Path
from datetime import datetime
from collections import Counter
import hashlib
import os

SOURCE_DIR = Path.home() / "source/repo/uqns/data/quran-metadata"
OUTPUT_DIR = Path.home() / "source/repo/mjportal/markdown/notes"

HEAD_LINES = 150
TAIL_LINES = 100


# --------------------------------------------------
# Tree Builder
# --------------------------------------------------

def build_tree(root, prefix=""):
    output = []

    entries = sorted(
        root.iterdir(),
        key=lambda x: (x.is_file(), x.name.lower())
    )

    for i, entry in enumerate(entries):
        connector = "└── " if i == len(entries) - 1 else "├── "

        output.append(prefix + connector + entry.name)

        if entry.is_dir():
            extension = "    " if i == len(entries) - 1 else "│   "
            output.extend(
                build_tree(entry, prefix + extension)
            )

    return output


# --------------------------------------------------
# SHA256
# --------------------------------------------------

def sha256sum(filepath):
    h = hashlib.sha256()

    with open(filepath, "rb") as f:
        while True:
            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# --------------------------------------------------
# Read head/tail
# --------------------------------------------------

def read_file_parts(filepath):

    try:
        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:
            lines = f.readlines()

        return {
            "head": "".join(lines[:HEAD_LINES]),
            "tail": "".join(lines[-TAIL_LINES:]),
            "line_count": len(lines)
        }

    except Exception as e:

        return {
            "head": f"ERROR: {e}",
            "tail": "",
            "line_count": 0
        }


# --------------------------------------------------
# Format Detector
# --------------------------------------------------

def detect_format(filepath):

    ext = filepath.suffix.lower()

    if ext == ".sql":
        return "SQL Dump"

    if ext == ".xml":
        return "XML"

    if ext == ".txt":
        return "Plain Text"

    return "Unknown"


# --------------------------------------------------
# Sample Line Analysis
# --------------------------------------------------

def sample_line(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:

            for line in f:

                line = line.strip()

                if line:
                    return line[:300]

    except Exception:
        pass

    return "N/A"


# --------------------------------------------------
# Main
# --------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    report_file = (
        OUTPUT_DIR /
        "uqns_quran-metadata_analysis.md"
    )

    files = sorted([
        p for p in SOURCE_DIR.rglob("*")
        if p.is_file()
    ])

    format_counter = Counter()

    total_size = 0

    with open(
        report_file,
        "w",
        encoding="utf-8"
    ) as md:

        md.write(
            "# UQNS Quran Text Dataset Analysis\n\n"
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

        # --------------------------------------
        # TREE
        # --------------------------------------

        md.write(
            "## Directory Tree\n\n"
        )

        md.write("```text\n")
        md.write("quran-text\n")

        for line in build_tree(SOURCE_DIR):
            md.write(line + "\n")

        md.write("```\n\n")

        # --------------------------------------
        # DATASET SUMMARY
        # --------------------------------------

        md.write(
            "## Dataset Summary\n\n"
        )

        md.write(
            f"- Total Files: {len(files)}\n"
        )

        md.write(
            f"- Total Directories: "
            f"{len([x for x in SOURCE_DIR.rglob('*') if x.is_dir()])}\n\n"
        )

        md.write(
            "---\n\n"
        )

        # --------------------------------------
        # FILE ANALYSIS
        # --------------------------------------

        for idx, file_path in enumerate(files, start=1):

            relative = file_path.relative_to(
                SOURCE_DIR
            )

            size_bytes = file_path.stat().st_size
            total_size += size_bytes

            size_mb = (
                size_bytes / 1024 / 1024
            )

            format_name = detect_format(
                file_path
            )

            format_counter[
                format_name
            ] += 1

            parts = read_file_parts(
                file_path
            )

            sha = sha256sum(
                file_path
            )

            sample = sample_line(
                file_path
            )

            md.write(
                f"# {idx}. {relative}\n\n"
            )

            md.write(
                "## Metadata\n\n"
            )

            md.write(
                f"- File Name: `{file_path.name}`\n"
            )

            md.write(
                f"- Relative Path: `{relative}`\n"
            )

            md.write(
                f"- File Type: `{format_name}`\n"
            )

            md.write(
                f"- Size: `{size_mb:.2f} MB`\n"
            )

            md.write(
                f"- Line Count: `{parts['line_count']}`\n"
            )

            md.write(
                "- Encoding: `UTF-8 (assumed)`\n"
            )

            md.write(
                f"- SHA256: `{sha}`\n\n"
            )

            md.write(
                "## Sample Structure\n\n"
            )

            md.write(
                "```text\n"
            )

            md.write(
                sample + "\n"
            )

            md.write(
                "```\n\n"
            )

            md.write(
                 f"## First {HEAD_LINES} Lines\n\n"
            )

            md.write(
                "```\n"
            )

            md.write(
                parts["head"].strip()
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                f"## Last {TAIL_LINES} Lines\n\n"
            )

            md.write(
                "```\n"
            )

            md.write(
                parts["tail"].strip()
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                "---\n\n"
            )

        # --------------------------------------
        # FINAL SUMMARY
        # --------------------------------------

        md.write(
            "# Final Statistics\n\n"
        )

        md.write(
            f"- Total Files Analyzed: {len(files)}\n"
        )

        md.write(
            f"- Total Dataset Size: "
            f"{total_size / 1024 / 1024:.2f} MB\n\n"
        )

        md.write(
            "## File Type Distribution\n\n"
        )

        for fmt, count in sorted(
            format_counter.items()
        ):

            md.write(
                f"- {fmt}: {count}\n"
            )

        md.write("\n")

        md.write(
            "# Notes For Enhancement Request\n\n"
        )

        md.write(
            "- Dataset structure documented.\n"
        )

        md.write(
            "- File formats documented.\n"
        )

        md.write(
            "- Representative content samples included.\n"
        )

        md.write(
            "- Integrity hashes recorded.\n"
        )

        md.write(
            "- Ready for architecture review and enhancement planning.\n"
        )

    print(
        f"\nReport generated:\n{report_file}\n"
    )


if __name__ == "__main__":
    main()

```

---

## generate_all_reports.py

**Purpose:** Master orchestrator that runs all dataset analysis tools.

### Metadata

- Filename: `generate_all_reports.py`
- Size: `0.41 KB`
- Lines: `23`
- SHA256: `407c4824a4f0335883f6aa2a74e645e7d7be41d4353d88197cafcb947c95d855`

### Full Content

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

---

## generate_dataset_analysis_toolkit_snapshot.py

**Purpose:** No description available.

### Metadata

- Filename: `generate_dataset_analysis_toolkit_snapshot.py`
- Size: `6.89 KB`
- Lines: `356`
- SHA256: `2d71de558749ea4e6581ecb0898aa4e0cbd4d3e07241971d7371d8247195d1e1`

### Full Content

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from pathlib import Path
from datetime import datetime
import hashlib

SOURCE_DIR = (
    Path.home()
    / "source/repo/uqns/tools/dataset-analysis"
)

OUTPUT_DIR = (
    Path.home()
    / "source/repo/mjportal/markdown/notes/uqns"
)

OUTPUT_FILE = (
    OUTPUT_DIR
    / "uqns-dataset-analysis-toolkit.md"
)


# -----------------------------------------------------
# SHA256
# -----------------------------------------------------

def sha256sum(filepath):

    h = hashlib.sha256()

    with open(filepath, "rb") as f:

        while True:

            chunk = f.read(1024 * 1024)

            if not chunk:
                break

            h.update(chunk)

    return h.hexdigest()


# -----------------------------------------------------
# TREE
# -----------------------------------------------------

def build_tree(root, prefix=""):

    output = []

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
                build_tree(
                    entry,
                    prefix + extension
                )
            )

    return output


# -----------------------------------------------------
# DESCRIPTION
# -----------------------------------------------------

DESCRIPTIONS = {

    "analyze_quran_text.py":
        "Analyzes Quran text datasets and generates structural documentation.",

    "analyze_quran_translations.py":
        "Analyzes Quran translation datasets across supported languages.",

    "analyze_quran_metadata.py":
        "Analyzes metadata structures used throughout the Quran dataset.",

    "analyze_quran_fonts.py":
        "Analyzes Quran font assets, typography metadata and font inventory.",

    "analyze_quran_pages.py":
        "Analyzes page-based Mushaf datasets including AI, PDF and PNG assets.",

    "analyze_branding_assets.py":
        "Analyzes branding, design assets, logos and documentation resources.",

    "generate_all_reports.py":
        "Master orchestrator that runs all dataset analysis tools.",

    "README.md":
        "Documentation and operational guide for the Dataset Analysis Toolkit.",
}


# -----------------------------------------------------
# TEXT FILE
# -----------------------------------------------------

def read_file(filepath):

    try:

        with open(
            filepath,
            "r",
            encoding="utf-8",
            errors="replace"
        ) as f:

            return f.read()

    except Exception as e:

        return f"ERROR: {e}"


# -----------------------------------------------------
# METADATA
# -----------------------------------------------------

def metadata(filepath):

    content = read_file(filepath)

    return {
        "size_kb":
            filepath.stat().st_size / 1024,

        "lines":
            len(content.splitlines()),

        "sha256":
            sha256sum(filepath)
    }


# -----------------------------------------------------
# MAIN
# -----------------------------------------------------

def main():

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    files = sorted(
        [
            p for p in SOURCE_DIR.iterdir()
            if p.is_file()
        ]
    )

    with open(
        OUTPUT_FILE,
        "w",
        encoding="utf-8"
    ) as md:

        # ---------------------------------

        md.write(
            "# UQNS Dataset Analysis Toolkit Snapshot\n\n"
        )

        md.write(
            f"Generated: {datetime.now()}\n\n"
        )

        md.write(
            "## Purpose\n\n"
        )

        md.write(
            "This document preserves the complete state "
            "of the Dataset Analysis Toolkit at the time "
            "of generation. It is intended for long-term "
            "archive, review, onboarding, maintenance "
            "and enhancement planning.\n\n"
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
            "dataset-analysis\n"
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

        # ---------------------------------

        md.write(
            "# File Inventory\n\n"
        )

        for file in files:

            info = metadata(file)

            description = DESCRIPTIONS.get(
                file.name,
                "No description available."
            )

            md.write(
                f"## {file.name}\n\n"
            )

            md.write(
                f"**Purpose:** {description}\n\n"
            )

            md.write(
                "### Metadata\n\n"
            )

            md.write(
                f"- Filename: `{file.name}`\n"
            )

            md.write(
                f"- Size: `{info['size_kb']:.2f} KB`\n"
            )

            md.write(
                f"- Lines: `{info['lines']}`\n"
            )

            md.write(
                f"- SHA256: `{info['sha256']}`\n\n"
            )

            md.write(
                "### Full Content\n\n"
            )

            ext = file.suffix.lower()

            if ext == ".py":

                md.write(
                    "```python\n"
                )

            elif ext == ".md":

                md.write(
                    "```markdown\n"
                )

            else:

                md.write(
                    "```text\n"
                )

            md.write(
                read_file(file)
            )

            md.write(
                "\n```\n\n"
            )

            md.write(
                "---\n\n"
            )

        # ---------------------------------

        md.write(
            "# Summary\n\n"
        )

        md.write(
            f"- Total Files: {len(files)}\n"
        )

        md.write(
            "- Snapshot Type: Complete Toolkit Archive\n"
        )

        md.write(
            "- Repository: UQNS\n"
        )

        md.write(
            "- Category: Documentation / Dataset Analysis\n"
        )

        md.write(
            "- Preservation Goal: Long-Term Maintainability\n"
        )

    print(
        f"\nCreated:\n{OUTPUT_FILE}\n"
    )


if __name__ == "__main__":
    main()

```

---

# Summary

- Total Files: 8
- Snapshot Type: Complete Toolkit Archive
- Repository: UQNS
- Category: Documentation / Dataset Analysis
- Preservation Goal: Long-Term Maintainability
