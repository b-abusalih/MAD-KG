# MAD-KG · Knowledge graphs for mobile app development

**[Software: Practice and Experience · 2026](https://doi.org/10.1002/spe.70093)** · [Text collections](#text-collections) · [Field guide](#field-guide) · [MAD-Onto](https://github.com/b-abusalih/MAD-Ontology) · [Cite this work](#citation)

How can a knowledge graph connect the technical concepts that developers discuss across different platforms? MAD-KG combines entity and relation extraction with the [MAD-Onto vocabulary](https://github.com/b-abusalih/MAD-Ontology) and language-model enrichment.

This repository contains **three CSV collections**. Use them to compare source schemas, explore record labels and prototype preprocessing for graph construction.

![The three files contain 10,000 Stack Overflow rows, 5,000 GitHub issue rows and 5,000 tweet rows. The corresponding distinct text counts are 6, 7 and 48.](overview.svg)

## Text collections

| File | Rows | Distinct text strings | Distinct labels |
| --- | ---: | ---: | ---: |
| [Stack Overflow questions](stackoverflow_questions_10000.csv) | 10,000 | 6 | 6 |
| [GitHub issues](github_issues_5000.csv) | 5,000 | 7 | 7 |
| [Tweets](tweets_5000.csv) | 5,000 | 48 | 7 |
| **Combined** | **20,000** | **61** | **14** |

Counts exclude headers. Each distinct string is counted exactly as it appears in the decoded `text` field. Identical label names across sources count once in the combined row. See [label counts by source](label-counts.csv) for the complete distribution.

**Choosing a unit of analysis.** Individual text strings recur with different labels and metadata. Record counts measure the size of each table. Distinct text counts measure the variety of input strings. To evaluate generalisation to unseen text, group identical strings before splitting and report how many groups remain in each partition.

## Field guide

| Field | Source | Interpretation |
| --- | --- | --- |
| `text`, `label` | All | Input string and record-level category |
| `timestamp` | All | Day/month/year and 24-hour time without a time zone |
| `repo_name`, `programming_language` | GitHub | Repository and language categories |
| `author` | GitHub and Stack Overflow | Source-specific author token |
| `tags` | Stack Overflow | Comma-separated tags inside a quoted CSV field |
| `votes`, `answers` | Stack Overflow | Integer counts |
| `username`, `device` | Tweets | User token and device category |
| `likes`, `retweets`, `replies` | Tweets | Integer interaction counts |

Each table spans 1–30 January 2024. Parse the values with `datetime.strptime(value, "%d/%m/%Y %H:%M")`. When combining sources, retain a source column and keep each source's user tokens separate.

## Profile the files

Run this example with standard Python from the repository root. The CSV reader preserves commas inside text and tags.

```python
from collections import Counter, defaultdict
import csv

for filename in ("stackoverflow_questions_10000.csv", "github_issues_5000.csv",
                 "tweets_5000.csv"):
    labels = Counter()
    categories = defaultdict(set)
    with open(filename, encoding="utf-8-sig", newline="") as f:
        for row in csv.DictReader(f):
            labels[row["label"]] += 1
            categories[row["text"]].add(row["label"])
    print(filename, sum(labels.values()), len(categories), len(labels))
    print(labels.most_common())
    print("Texts with multiple labels", sum(len(v) > 1 for v in categories.values()))
```

## Connect records to the ontology

Preserve the source filename and row number before transforming any text. For each technical term you identify, look up candidate classes and individuals in the [MAD-Onto term index](https://github.com/b-abusalih/MAD-Ontology). Store the full IRI with the source evidence. This matters when a short name such as `Hybrid` occurs in more than one namespace.

The CSV labels describe whole records. To reproduce the paper's entity and relation extraction results, you would also need span annotations, reference relations, model settings and evaluation partitions. The three tables contain neither trained weights nor a graph export.

## Citation

Bilal Abu-Salih, Salihah Alotaibi, Mohammed Alkhathami, Ruba Abukhurma, Basima Elshqeirat, Hamad Alsawalqah, Muder Almiani (2026). [MAD-KG: A Hybrid Knowledge Graph Construction Framework for Mobile App Development Domain](https://doi.org/10.1002/spe.70093). *Software: Practice and Experience*, **56**(11), 1390–1410.

[BibTeX](paper.bib) · [Citation metadata](CITATION.cff) · [Tagged release](https://github.com/b-abusalih/MAD-KG/releases/tag/KnowledgeGraph)

Record the commit used in your analysis. The figures and counts here refer to [`27ad6912`](https://github.com/b-abusalih/MAD-KG/tree/27ad69129b460e6fdba56513d2b449139dbe85b7). [SHA256SUMS](SHA256SUMS) lists the checksums of the original research files.
