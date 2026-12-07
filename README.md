# 🔍 DeskScout

**Fast, 100% Offline Local Document Search & Indexing Engine**

DeskScout is a lightweight, standalone desktop utility designed to index and search gigabytes of unorganized local documents (`.docx`, `.doc`, `.xlsx`, `.xls`, `.pdf`, `.rtf`, `.txt`, `.csv`) in milliseconds—with **zero cloud dependencies, zero telemetry, and strict read-only file safety**.

[🇷🇺 Описание на русском языке ниже](#-описание-на-русском-языке)

---

## Key Features

* **100% Offline & Air-Gapped Ready:** Runs completely locally without internet access. No data ever leaves your machine.
* **Standalone Portable Executable:** Compiled into a single `DeskScout.exe`—requires no Python installation, no admin rights, and no external office suites (MS Word/Excel) to parse legacy `.doc` and `.xls` binaries.
* **Multi-Threaded Incremental Indexing:** Uses parallel worker threads to extract text and builds a compact local SQLite index (`search_index.db`). Subsequent scans skip unmodified files automatically.
* **Smart Root/Stem Search:** Ignores word endings (supports both Cyrillic and Latin) to match all morphological forms in a single query.
* **Deep Content Parsing:** Extracts text from paragraphs, **Word tables**, Excel sheets, PDF pages, and legacy binary formats.
* **Instant Context Preview & Filtering:** Highlights matched keywords in context, cycles through multiple occurrences inside a single file, and filters results by file type and modification year.

---

## Architecture Flow

```text
[ Target Directory (GBs of Raw Files) ]
               │
               ▼  Multi-Threaded Read-Only Scanner
┌─────────────────────────────────────────┐
│  Format Parsers (No MS Office Needed)   │ ──► (DOCX/XLSX XML, PDF, Legacy DOC/XLS Binary)
└─────────────────────────────────────────┘
               │
               ▼  Incremental Mtime Check
┌─────────────────────────────────────────┐
│  Local SQLite Index (search_index.db)   │ ──► (Compact Storage, Instant Lookups)
└─────────────────────────────────────────┘
               │
               ▼  Query Engine & UI (RU / EN)
┌─────────────────────────────────────────┐
│  Stemming, Filters & Context Highlighter│ ──► (Direct File Launch / Folder Open)
└─────────────────────────────────────────┘
```

---

## Compliance & Data Safety Standard

* **Strict Read-Only Access:** DeskScout never modifies, moves, renames, or deletes source documents on disk.
* **Zero External Network Calls:** Ideal for corporate environments, legal archives, and restricted workstations where cloud AI or third-party indexing services are prohibited.

---

## Quick Start

1. Go to the **[Releases](../../releases)** section and download `DeskScout.exe`.
2. Place it in any folder or run directly from a USB flash drive.
3. Click **Select Folder...** -> **Index** to build your local search database once.
4. Type your keywords and press **Enter** for instant full-text search.

---

## 🇷🇺 Описание на русском языке

**DeskScout** — автономный локальный поисковик по содержимому документов для разбора больших рабочих архивов (`.docx`, `.doc`, `.xlsx`, `.xls`, `.pdf`, `.rtf`, `.txt`, `.csv`).

### Основные возможности:
* **Полная автономность и безопасность:** работает без интернета и облаков, ничего не отправляет наружу и открывает исходные файлы строго в режиме «только чтение».
* **Один портативный файл (`DeskScout.exe`):** не требует установки, прав администратора, Python или установленного MS Office (старые `.doc` и `.xls` читаются напрямую на уровне байтов).
* **Многопоточная индексация:** один раз собирает компактную базу `search_index.db`, после чего поиск по гигабайтам файлов занимает доли секунды. При повторном запуске проверяет только новые и измененные файлы.
* **Умный поиск и предпросмотр:** ищет по корню слова (без учета окончаний), читает таблицы внутри Word, фильтрует по годам и типам файлов, подсвечивает найденные слова в тексте и позволяет листать совпадения внутри длинных документов.
