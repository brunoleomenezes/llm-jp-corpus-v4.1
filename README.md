# LLM-jp Corpus v4.1

This repository contains LLM-jp Corpus v4.1, used as part of the corpus mixture for the Phase 2 pretraining of the LLM-jp-4 model series.

## Directory Structure

```
. (Total token # : 18T)
├── en (18T)
│   ├── en_fineweb-rescored (67B)
│   ├── en_megamath-web-pro-max-oss (18T) *As of March 31, only data with a score of 1 or higher used for training are released.
├── code (720B)
│   ├── code_stack-v2 (720B)
```

( ) : Number of tokens counted with llm-jp-tokenizer v4

Each jsonl file consists of a `text` key with the text content and additional keys that contain information such as document IDs and a URLs.

## Details and License of Each Sub-corpus

- en
  - en_fineweb-rescored
    - Texts from the FineWeb dataset.
    - Each text is assigned an educational score following [the FineWeb-Edu methodology](https://arxiv.org/abs/2406.17557). We used the [Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B) model for labeling.
    - License: [ODC-BY](https://creativecommons.org/licenses/by/4.0/) (Users must also comply with [Common Crawl terms of use](https://commoncrawl.org/terms-of-use).)
  - en_megamath-web-pro-max-oss
    - A mathematics-domain text corpus, constructed by following [the MegaMath-Web-Pro-Max dataset](https://huggingface.co/datasets/OctoThinker/MegaMath-Web-Pro-Max).
    - We used the [gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b) model for labeling and paraphrasing texts.
    - License: [ODC-BY](https://creativecommons.org/licenses/by/4.0/) (Users must also comply with [Common Crawl terms of use](https://commoncrawl.org/terms-of-use).)
- code
  - code_stack-v2
    - Code derived from the Stack v2 dataset.
    - License: Each repository follows its own license

Copyright for each document in this dataset belongs, in principle, to the original author of the document.
This dataset is intended for use in pretraining large language models, and is distributed from a server located in Japan to comply with Japanese copyright law.
Usage, including redistribution, is permitted within the scope of each license, but please note that Japanese copyright law may not apply if redistributed from servers outside Japan.

## Change log

* [2026/03/31] Initial release

## Contact

For requests to remove documents from the corpus or for other inquiries, please contact us at: llm-jp-corpus (at) nii.ac.jp
