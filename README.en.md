---
license: cc-by-nc-nd-4.0
viewer: false
task_categories:
- text-to-speech
language:
- zh
- en
- ja
- ko
tags:
- WutheringWaves
- kuroGames
pretty_name: Wuthering Waves Game Character Voice Dataset
---

# Wuthering Waves Game Character Voice Dataset
This repository is the integration code for the [aihobbyist/WutheringWaves_Dataset](https://www.modelscope.cn/datasets/aihobbyist/WutheringWaves_Dataset) provided by [AI Hobbyist](https://www.modelscope.cn/organization/aihobbyist), with the final right of interpretation belonging to [KUROGAME](https://mc.kurogames.com). The integration code aims to provide a more convenient usage solution for the community: for `Python` developers, only a few lines of code are needed to automatically search, download, split by language, and normalize on demand, instead of manually searching for and downloading the cumbersome complete package to accommodate users with different backgrounds and thresholds. The integration code is provided by [Genius-Society](https://www.modelscope.cn/organization/Genius-Society). If you need to use the compressed package version of the data source and write your own data processing scripts, you can go to [aihobbyist/WutheringWaves_Dataset](https://www.modelscope.cn/datasets/aihobbyist/WutheringWaves_Dataset) to support the original author.

## Environment
```bash
pip install datasets==3.6
```

## Supported characters
[Supported Character list](https://res.acgnai.top)

## Splits
| Language | Chinese | Japanese | English | Korean |
| :------: | :-----: | :------: | :-----: | :----: |
|  Split   |  `zh`   |   `jp`   |  `en`   |  `kr`  |

## Usage
```python
from datasets import load_dataset

ds = load_dataset(
    "Genius-Society/wwTTS",
    name="椿",  # The Chinese name of the character
    split="en",  # Choose a language
    cache_dir="./__pycache__",  # The cache location of the dataset
    trust_remote_code=True,
)

for item in ds:
    print(item)
```

## Maintenance
```bash
git clone -b main git@hf.co:datasets/Genius-Society/wwTTS
cd wwTTS
```

## Mirror
<https://www.modelscope.cn/datasets/Genius-Society/wwTTS>

## Thanks
 - <https://pan.ai-hobbyist.com>
 - <https://mc.kurogames.com>