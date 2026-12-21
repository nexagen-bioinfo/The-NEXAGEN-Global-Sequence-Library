---
title: "CLAUDE.md — Claude & AI Agent Instructions for LLM Wiki"
repo: "nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library"
organization: "nexagen-bioinfo"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, claude, karpathy-architecture]
created: 2026-12-20
updated: 2026-12-20
---

# CLAUDE.md — LLM Wiki Instructions (`The-NEXAGEN-Global-Sequence-Library`)

## 🇬🇧 English

### Role & Grounding Mandate
This file provides agent instructions for Claude and compatible coding/research assistants working inside `nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library`. It mirrors and reinforces the canonical schema in [AGENTS.md](AGENTS.md).

- **Strict Grounding:** Only report files, sequences, organisms, tools, scripts, and commits directly observed in the repository. Currently, the repository is at its initial scaffold stage containing [README.md](README.md) and `.DS_Store`—do not invent sequence datasets or analysis pipelines that do not yet exist.
- **Layer Boundaries:** Never alter or overwrite Layer 1 raw sources unless explicitly instructed by the repository maintainer. Maintain all knowledge synthesis inside `wiki/` (Layer 2).
- **Navigation Entry Point:** Always start by reading [wiki/index.md](wiki/index.md), [wiki/overview.md](wiki/overview.md), and [wiki/raw/README.md](wiki/raw/README.md).
- **Operations:** Follow the **Ingest**, **Query**, and **Lint** workflows defined in [AGENTS.md](AGENTS.md), logging every ingest or lint pass in [wiki/log.md](wiki/log.md).
- **Bilingual Standard & Links:** Write complete `🇬🇧 English` and `🇦🇿 Azərbaycan dili` sections in every wiki file, include full YAML frontmatter, and use relative `[Label](path.md)` links for Obsidian Graph View integrity.

---

## 🇦🇿 Azərbaycan dili

### Rol və Faktlara Söykənmə Tələbi
Bu fayl `nexagen-bioinfo/The-NEXAGEN-Global-Sequence-Library` repozitoriyasında işləyən Claude və uyğun AI köməkçiləri üçün təlimatları müəyyən edir. [AGENTS.md](AGENTS.md) faylındakı əsas sxemi tamamlayır və əks etdirir.

- **Sərt Faktlara Söykənmə:** Yalnız repozitoriyada bilavasitə müşahidə olunan fayllar, ardıcıllıqlar, orqanizmlər, alətlər, skriptlər və commit-lər barədə məlumat verin. Hazırda repozitoriya ilkin başlanğıc mərhələsindədir və yalnız [README.md](README.md) ilə `.DS_Store` fayllarını ehtiva edir — hələ mövcud olmayan ardıcıllıq verilənləri və ya analiz boru kəmərləri uydurmayın.
- **Qat Sərhədləri:** Repozitoriya sahibi açıq şəkildə tələb etmədikcə Qat 1 xam mənbələrini dəyişdirməyin. Bütün bilik sintezini `wiki/` (Qat 2) daxilində aparın.
- **Naviqasiya Başlanğıcı:** Hər zaman əvvəlcə [wiki/index.md](wiki/index.md), [wiki/overview.md](wiki/overview.md) və [wiki/raw/README.md](wiki/raw/README.md) fayllarını oxuyun.
- **Əməliyyatlar:** [AGENTS.md](AGENTS.md) faylında təyin edilmiş **Ingest**, **Query** və **Lint** axınlarına əməl edin və hər bir əməliyyatı [wiki/log.md](wiki/log.md) jurnalında qeyd edin.
- **İkidilli Standart və Keçidlər:** Hər viki faylında tam `🇬🇧 English` və `🇦🇿 Azərbaycan dili` bölmələri yazın, tam YAML frontmatter əlavə edin və Obsidian Graph View bütövlüyü üçün nisbi `[Etiket](yol.md)` keçidlərindən istifadə edin.
