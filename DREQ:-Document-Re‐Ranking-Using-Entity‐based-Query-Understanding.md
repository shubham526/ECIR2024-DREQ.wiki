Shubham Chatterjee, Iain Mackie, Jeff Dalton. 2024. [DREQ: Document Re-Ranking Using Entity-based Query Understanding](https://arxiv.org/abs/2401.05939). In _Proceedings of the 46th European Conference on Information Retrieval (ECIR 2024) ._

This is an online appendix for the paper. This page contains:
- Instructions on how to execute the code. 
- Links to datasets used and additional resources developed for this paper.

All data associated with this work is licensed and released under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa]. The TREC datasets used in this work are subject to individual license restrictions.

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png

# 1. Downloads
## 1.1. Publicly available datasets

| Resource | Links |
|:--------|:-------------|
| CODEC | [[Github]](https://github.com/grill-lab/CODEC) [[Paper]](https://github.com/grill-lab/CODEC) |

## 1.2. Datasets that require a license

| Resource | Links | Comments |
|:--------|:-------------|:-------------|
| TREC Robust 2004 | [[Website]](https://trec.nist.gov/data/robust/04.guidelines.html) [[Collection]](https://trec.nist.gov/data/cd45/index.html) [[Queries]](https://trec.nist.gov/data/robust/04.testset.gz) [[Ground truth]](https://trec.nist.gov/data/robust/qrels.robust2004.txt) [[Paper]](https://www.nist.gov/publications/overview-trec-2004-robust-retrieval-track#:~:text=The%202004%20edition%20of%20the,performing%20topics%20to%20be%20investigated.) | -- |
| TREC Core 2018 | [[Website]](https://trec-core.github.io/2018/) [[Collection]](https://trec.nist.gov/data/wapost/) [[Queries]](https://trec.nist.gov/data/core/topics2018.txt) [[Ground truth]](https://trec.nist.gov/data/core/qrels2018.txt) | Uses **v2** of the TREC Washington Post collection |
| TREC News 2021 | [[Website]](http://trec-news.org/) [[Collection]](https://trec.nist.gov/data/wapost/) [[Queries]](https://trec.nist.gov/data/news/2021/newsir21-topics.txt) [[Ground truth]](https://trec.nist.gov/data/news/2021/qrels.background) | Uses **v4** of the TREC Washington Post collection. We address the **background linking** task in our work.|

## 1.3. Resources released with this work

| Resource | Comments |
|:--------|:-------------|
| [TREC Robust 2004](https://drive.google.com/drive/folders/1yDMZVi_fA0u8bNG-2jHMAUoiJx3twVkw?usp=sharing) | Data, runs, and BERT checkpoints for the document and entity ranking task.|
| TREC Core 2018 | [[Website]](https://trec-core.github.io/2018/) [[Collection]](https://trec.nist.gov/data/wapost/) [[Queries]](https://trec.nist.gov/data/core/topics2018.txt) [[Ground truth]](https://trec.nist.gov/data/core/qrels2018.txt) | Uses **v2** of the TREC Washington Post collection |
| TREC News 2021 | [[Website]](http://trec-news.org/) [[Collection]](https://trec.nist.gov/data/wapost/) [[Queries]](https://trec.nist.gov/data/news/2021/newsir21-topics.txt) [[Ground truth]](https://trec.nist.gov/data/news/2021/qrels.background) | Uses **v4** of the TREC Washington Post collection. We address the **background linking** task in our work.|

