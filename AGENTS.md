---
title: "AGENTS.md — LLM Wiki Schema & Operating Rules"
repo: "nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library"
organization: "nexagen-bioinfo"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, agents, karpathy-architecture]
created: 2026-12-20
updated: 2026-12-20
---

# AGENTS.md — LLM Wiki Schema (`The-NEXAGEN-Global-Sequence-Library`)

## 🇬🇧 English

### 1. Purpose & Karpathy 3-Layer LLM Wiki Architecture
This repository maintains a persistent, structured **LLM Wiki** built on Andrej Karpathy's 3-layer knowledge architecture so agents and contributors share an accurate, continuously updated understanding of `nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library`:

1. **Layer 1 — Raw Sources (`../README.md`, repository root files):** Immutable primary sources. Never fabricate datasets, organisms, scripts, or results; catalog raw sources in [wiki/raw/README.md](wiki/raw/README.md).
2. **Layer 2 — The Wiki (`wiki/`):** Curated, cross-linked bilingual Markdown knowledge base:
   - [wiki/index.md](wiki/index.md) — Master catalog of all wiki pages and repository Markdown documents.
   - [wiki/overview.md](wiki/overview.md) — Project overview, current repository state, and structure.
   - [wiki/log.md](wiki/log.md) — Append-only chronological record of wiki operations.
   - `wiki/entities/`, `wiki/concepts/`, `wiki/syntheses/` — Grounded entity, domain concept, and synthesis pages.
3. **Layer 3 — The Schema (`AGENTS.md`, `CLAUDE.md`):** Operating rules, frontmatter specification, bilingual policy, and linking conventions governing how AI agents maintain the wiki.

### 2. Three Core Operations
- **Ingest:** Inspect real repository files (`README.md`, git history, newly added sequence analyses or scripts), record them in [wiki/raw/README.md](wiki/raw/README.md), create or update relevant pages under `wiki/entities/`, `wiki/concepts/`, and `wiki/syntheses/`, update [wiki/index.md](wiki/index.md), and append `## [YYYY-MM-DD] ingest | ...` to [wiki/log.md](wiki/log.md).
- **Query:** Answer user questions by reading [wiki/index.md](wiki/index.md) first, navigating linked wiki pages and raw sources, and citing only verified files, symbols, and facts.
- **Lint:** Audit all links, verify YAML frontmatter on every wiki file, ensure zero orphan pages, check EN+AZ parity, confirm strict grounding against actual repository files, and append `## [YYYY-MM-DD] lint | ...` to [wiki/log.md](wiki/log.md).

### 3. Bilingual EN + AZ Rule
Every file created or updated in the wiki (and schema files) MUST contain complete, high-quality, equivalent sections in **both** English (`🇬🇧 English`) and Azerbaijani (`🇦🇿 Azərbaycan dili`). Never leave one language as a stub or machine-garbled placeholder.

### 4. YAML Frontmatter Convention
Every Markdown file in `wiki/` (and schema files `AGENTS.md`, `CLAUDE.md`) MUST begin with:
```yaml
---
title: "..."
repo: "nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library"
organization: "nexagen-bioinfo"
type: index | overview | entity | concept | synthesis | raw-index | log | schema
languages: [en, az]
tags: [llm-wiki, ...]
created: 2026-12-20
updated: 2026-12-20
---
```

### 5. Obsidian Linking & Graph View Rules
- Use **relative Markdown links** (`[Label](relative/path.md)`) rather than ambiguous wiki-links (`[[file]]`) so links resolve identically in standalone repo vaults and multi-repo organization vaults without colliding on `index.md` or `log.md`.
- Every page MUST be linked from [wiki/index.md](wiki/index.md) and cross-linked with related pages so Obsidian Graph View contains **zero orphan pages**.

---

## 🇦🇿 Azərbaycan dili

### 1. Məqsəd və Karpathy 3-Qatlı LLM Wiki Memarlığı
Bu repozitoriya Andrey Karpathy-nin 3-qatlı bilik memarlığı əsasında qurulmuş davamlı **LLM Wiki** sistemini saxlayır ki, agentlər və töhfəçilər `nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library` haqqında dəqiq və aktual anlayışa malik olsunlar:

1. **Qat 1 — Xam Mənbələr (`../README.md`, repozitoriyanın kök faylları):** Dəyişdirilməz ilkin mənbələr. Heç vaxt uydurma verilənlər bazası, orqanizm, skript və ya nəticə əlavə etməyin; xam mənbələri [wiki/raw/README.md](wiki/raw/README.md) faylında kataloqlaşdırın.
2. **Qat 2 — Viki (`wiki/`):** Çarpaz əlaqəli ikidilli Markdown bilik bazası:
   - [wiki/index.md](wiki/index.md) — Bütün viki səhifələrinin və repozitoriyadakı Markdown sənədlərinin baş kataloqu.
   - [wiki/overview.md](wiki/overview.md) — Layihənin icmalı, cari repozitoriya vəziyyəti və quruluşu.
   - [wiki/log.md](wiki/log.md) — Yalnız əlavə edilən xronoloji əməliyyat jurnalı.
   - `wiki/entities/`, `wiki/concepts/`, `wiki/syntheses/` — Real faktlara söykənən obyekt, konsept və sintez səhifələri.
3. **Qat 3 — Sxem (`AGENTS.md`, `CLAUDE.md`):** Vikinin AI agentləri tərəfindən idarə olunmasını tənzimləyən qaydalar, YAML frontmatter standartı, ikidilli siyasət və keçid konvensiyaları.

### 2. Üç Əsas Əməliyyat
- **Ingest (Daxiletmə):** Real repozitoriya fayllarını (`README.md`, git tarixçəsi, yeni əlavə olunmuş ardıcıllıq analizləri və ya skriptlər) yoxlayın, [wiki/raw/README.md](wiki/raw/README.md) faylında qeydə alın, `wiki/entities/`, `wiki/concepts/` və `wiki/syntheses/` altında səhifələr yaradın və ya yeniləyin, [wiki/index.md](wiki/index.md) faylını yeniləyin və [wiki/log.md](wiki/log.md) jurnalına `## [YYYY-MM-DD] ingest | ...` qeydi əlavə edin.
- **Query (Sorğu):** İstifadəçi suallarını cavablandırarkən əvvəlcə [wiki/index.md](wiki/index.md) səhifəsini oxuyun, əlaqəli viki səhifələrinə və xam mənbələrə keçid edin və yalnız yoxlanılmış fayllara, simvollara və faktlara istinad edin.
- **Lint (Audit):** Bütün keçidləri yoxlayın, hər viki faylında YAML frontmatter-in mövcudluğunu təsdiqləyin, yetim (əlaqəsiz) səhifə qalmadığına əmin olun, EN+AZ bərabərliyini yoxlayın, real repozitoriya fayllarına uyğunluğu təsdiqləyin və [wiki/log.md](wiki/log.md) jurnalına `## [YYYY-MM-DD] lint | ...` yazın.

### 3. İkidilli EN + AZ Qaydası
Vikidə (və sxem fayllarında) yaradılan və ya yenilənən hər bir fayl **həm** İngilis (`🇬🇧 English`), **həm də** Azərbaycan (`🇦🇿 Azərbaycan dili`) dillərində tam, keyfiyyətli və ekvivalent məzmuna malik OLMALIDIR. Heç bir dili natamam qaralama kimi saxlamayın.

### 4. YAML Frontmatter Konvensiyası
`wiki/` qovluğundakı hər bir Markdown faylı (və `AGENTS.md`, `CLAUDE.md` sxem faylları) yuxarıda göstərilən standart YAML frontmatter bloku ilə başlamalıdır.

### 5. Obsidian Keçidləri və Qraf Görünüşü Qaydaları
- Qeyri-müəyyən `[[fayl]]` keçidləri əvəzinə **nisbi Markdown keçidlərindən** (`[Etiket](nisbi/yol.md)`) istifadə edin ki, keçidlər həm tək repozitoriya vault-larında, həm də çox-repozitoriyalı Təşkilat vault-larında `index.md` və `log.md` ad toqquşması olmadan işləsin.
- Hər səhifə [wiki/index.md](wiki/index.md) daxilindən əlaqələndirilməli və digər səhifələrlə çarpaz bağlanmalıdır ki, Obsidian Graph View-da **sıfır yetim səhifə** olsun.
