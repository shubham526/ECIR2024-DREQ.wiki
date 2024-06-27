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

### 1.3.1. Data and runs 

We release the data, runs, and BERT checkpoints for the document and entity ranking tasks the paper addresses. Additionally, we also release the checkpoints and runs for the baselines in the paper. 

Download the `tar.gz` file and extract the files using `tar -xvzf <file name>`. For example, `tar -xzvf robust04.tar.gz`. 
<table>
  <tr>
    <th style="width: 20%;">Resource</th>
    <th style="width: 20%;">Size</th>
    <th style="width: 20%;">File</th>
    <th style="width: 40%;">Checksum</th>
  </tr>
  <tr>
    <td><a href="https://drive.google.com/uc?export=download&id=1Czqo3GacO69ngtV371ZRB5J2cduV7HEd">TREC Robust 2004</a></td>
    <td>74 GB</td>
    <td><code>robust04.tar.gz</code></td>
    <td><code>5f777d77634a44eb8e6754fbec7eff7562b5f74a867ded474032ecdcadc3bc52</code></td>
  </tr>
  <tr>
    <td><a href="https://drive.google.com/uc?export=download&id=1w05pDjPdvBKNbzd8VKWX6PIWS7hv-54R">TREC Core 2018</a></td>
    <td>25 GB</td>
    <td><code>core18.tar.gz</code></td>
    <td><code>0532e2876c6c795f47781de5ec6aa2929638565503659f306b097b253ccb0b41</code></td>
  </tr>
  <tr>
    <td><a href="https://drive.google.com/uc?export=download&id=1u4kqYGZ6asH6UnucyYrOr_v-itLkQaF9">TREC News 2021</a></td>
    <td>40 GB</td>
    <td><code>news21.tar.gz</code></td>
    <td><code>29cdf5a13349e0afef6b1af49225eb7b231bd6f924a53fcdad54e70b11c8a3ea</code></td>
  </tr>
</table>

### 1.3.2. Entity linked corpus

We also release the entity-linked corpus (in `jsonl` format) for TREC Robust 2004, TREC Core 2018, and TREC News 2021 tracks. These were created using the [`wat_entity_linker.py`](https://github.com/shubham526/ECIR2024-DREQ/blob/main/help/wat_entity_linker.py) script. 

The files are gzip compressed. You can extract them like this: `gzip -d <file name>.gz`, for example, `gzip -d robust04.jsonl.gz`.

An example line from Robust04 is given below (all entity links not included, this is just for illustration purposes).

```
{
  "doc_id": "FR940602-0-00015",
  "entities": [
    {
      "wikipedia_title": "Licensee",
      "wikipedia_id": 1416148,
      "start": 7,
      "end": 15,
      "rho": 0.18016163150189304,
      "prior_prob": 1
    },
    {
      "wikipedia_title": "Valuation_(finance)",
      "wikipedia_id": 347107,
      "start": 42,
      "end": 51,
      "rho": 0.3992552513381458,
      "prior_prob": 0.6956521739130435
    },
    {
      "wikipedia_title": "Board_of_directors",
      "wikipedia_id": 4822,
      "start": 75,
      "end": 93,
      "rho": 0.43899279512062406,
      "prior_prob": 0.9747612551159618
    },
    {
      "wikipedia_title": "General_partnership",
      "wikipedia_id": 1730791,
      "start": 97,
      "end": 113,
      "rho": 0.2597538953782255,
      "prior_prob": 1
    },
    {
      "wikipedia_title": "Goddess_of_Democracy",
      "wikipedia_id": 338847,
      "start": 128,
      "end": 139,
      "rho": 0.05182476683288683,
      "prior_prob": 1
    },
    {
      "wikipedia_title": "Policy",
      "wikipedia_id": 375091,
      "start": 143,
      "end": 151,
      "rho": 0.6024774968047285,
      "prior_prob": 0.6777777777777778
    },
    {
      "wikipedia_title": "Subroutine",
      "wikipedia_id": 32177451,
      "start": 156,
      "end": 166,
      "rho": 0.43776806101753707,
      "prior_prob": 0.35714285714285715
    },
    {
      "wikipedia_title": "501(c)_organization",
      "wikipedia_id": 1979418,
      "start": 192,
      "end": 199,
      "rho": 0.280757637061172,
      "prior_prob": 0.015889830508474576
    },
    {
      "wikipedia_title": "Addendum",
      "wikipedia_id": 3955851,
      "start": 212,
      "end": 220,
      "rho": 0.30116301625725855,
      "prior_prob": 0.17132867132867133
    },
    {
      "wikipedia_title": "Document",
      "wikipedia_id": 161228,
      "start": 225,
      "end": 238,
      "rho": 0.49391808366516277,
      "prior_prob": 0.01639344262295082
    },
    {
      "wikipedia_title": "Licensee",
      "wikipedia_id": 1416148,
      "start": 244,
      "end": 252,
      "rho": 0.2477728035292781,
      "prior_prob": 1
    },
    {
      "wikipedia_title": "Computer_file",
      "wikipedia_id": 7077,
      "start": 295,
      "end": 300,
      "rho": 0.29696356028099685,
      "prior_prob": 0.72
    },
    {
      "wikipedia_title": "Valuation_(finance)",
      "wikipedia_id": 347107,
      "start": 301,
      "end": 312,
      "rho": 0.643848245879391,
      "prior_prob": 0.6495726495726496
    },
    {
      "wikipedia_title": "Valuation_(finance)",
      "wikipedia_id": 347107,
      "start": 331,
      "end": 340,
      "rho": 0.672156729595068,
      "prior_prob": 0.6495726495726496
    },
    {
      "wikipedia_title": "Portfolio_(finance)",
      "wikipedia_id": 1436843,
      "start": 368,
      "end": 377,
      "rho": 0.7393521399194481,
      "prior_prob": 0.6413043478260869
    },
    {
      "wikipedia_title": "Cost",
      "wikipedia_id": 166789,
      "start": 388,
      "end": 396,
      "rho": 0.6999661109799722,
      "prior_prob": 0.09259259259259259
    },
    {
      "wikipedia_title": "Fair_value",
      "wikipedia_id": 644005,
      "start": 410,
      "end": 420,
      "rho": 0.6599610580617117,
      "prior_prob": 1
    },
    {
      "wikipedia_title": "Fair_value",
      "wikipedia_id": 644005,
      "start": 438,
      "end": 448,
      "rho": 0.6338674814709283,
      "prior_prob": 1
    },
    {
      "wikipedia_title": "Methodology",
      "wikipedia_id": 620667,
      "start": 455,
      "end": 470,
      "rho": 0.5453811201928608,
      "prior_prob": 0.9553679131483716
    },
    {
      "wikipedia_title": "Data",
      "wikipedia_id": 18985040,
      "start": 486,
      "end": 490,
      "rho": 0.5994535228916558,
      "prior_prob": 0.8310862375985755
    },
  ]
}
```

<table>
  <tr>
    <th style="width: 20%;">Resource</th>
    <th style="width: 20%;">Size</th>
    <th style="width: 20%;">File</th>
    <th style="width: 40%;">Checksum</th>
  </tr>
  <tr>
    <td><a href="https://drive.google.com/uc?export=download&id=1KK0eE6_2oSYUJYiOfgUskouAZCJ269Xy">TREC Robust 2004</a></td>
    <td>180 MB</td>
    <td><code>robust04.jsonl.gz</code></td>
    <td><code>cd630d0e6d609af0fa1065e015106220abd16ba363e1319467b191f4e9f9f2b5</code></td>
  </tr>
  <tr>
    <td><a href="https://drive.google.com/uc?export=download&id=16bMHg4iFkdxmM8RpxhvdkDNjvDdjTHKA">TREC Core 2018</a></td>
    <td>3.5 GB</td>
    <td><code>core18.jsonl.gz</code></td>
    <td><code>a63b8928ebbf6277447c28f1e71f522f5d8ae33941aef130eb7e4b8a347cde7b</code></td>
  </tr>
  <tr>
    <td><a href="https://drive.google.com/uc?export=download&id=1dGkhfjK3AhRnBmXnO2ml7gS59Tc-jG-H">TREC News 2021</a></td>
    <td>4.7 GB</td>
    <td><code>news21.jsonl.gz</code></td>
    <td><code>46a1eff3d09a0d2daaf3f24ef7543407d67f2025725d29e4fd74361d6b7987ce</code></td>
  </tr>
</table>


