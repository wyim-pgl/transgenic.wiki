# TransGenic Wiki

Welcome to the TransGenic wiki! This documentation covers the Alternative Splicing (AS) evaluation pipeline for the revision.

## Contents

- [[Reference Datasets]] - Download and setup reference genomes/annotations
- [[AS Evaluation Pipeline]] - Step-by-step analysis workflow
- [[Metrics Definitions]] - Detailed explanation of evaluation metrics
- [[Reviewer Response]] - Addressing reviewer concerns

## Quick Links

| Resource | Description |
|----------|-------------|
| [Main Repository](https://github.com/wyim-pgl/transgenic) | TransGenic source code |
| `revision/` | Revision analysis scripts and data |
| `examples/` | Example prediction files |

## Revision Overview

### Reviewer Core Criticism
> Base-level F1 is inappropriate for evaluating alternative splicing (AS)

### Our Response
We provide comprehensive transcript-level and splice event-level metrics:

1. **Transcript-level accuracy** (GFFCompare)
   - Isoform Recall / Precision / F1

2. **Splice event recovery** (rMATS-style)
   - Exon Skipping (SE)
   - Alternative 5'/3' Splice Sites (A5SS/A3SS)
   - Intron Retention (IR)

3. **Isoform count distribution**
   - Per-gene isoform count comparison

## Environment Setup

```bash
# Create conda/micromamba environment
micromamba create -f revision/environment.revision.yml
micromamba activate transgenic-revision

# Download reference data
bash revision/scripts/01_download_references.sh
```
