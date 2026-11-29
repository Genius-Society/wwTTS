---
license: CC-BY-NC-ND
text:
  text-to-speech:
    language:
      - zh
      - jp
      - en
      - kr
tags:
  - TTS
  - mc
  - ww
  - Wuthering Waves
  - KUROGAME
viewer: false
---

# 简介
本仓库为由 [AI Hobbyist](https://www.modelscope.cn/organization/aihobbyist) 提供的 [aihobbyist/WutheringWaves_Dataset](https://www.modelscope.cn/datasets/aihobbyist/WutheringWaves_Dataset) 数据集的集成代码，最终解释权均归 [库洛游戏](https://mc.kurogames.com) 所有。集成代码旨在为社区提供更加便捷的使用方案：对于 `Python` 开发者仅需几行代码即可实现自动按需查找、下载、按语言拆分以及正规化，而非手动搜索和下载笨重的完整包以照顾不同背景和门槛的使用者。集成代码由 [Genius-Society](https://www.modelscope.cn/organization/Genius-Society) 提供，若您需要使用压缩包版数据源并自行编写数据处理脚本，可转至 [aihobbyist/WutheringWaves_Dataset](https://www.modelscope.cn/datasets/aihobbyist/WutheringWaves_Dataset) 支持原作者。

## 环境
```bash
pip install py7zr modelscope[framework]
```

## 支持角色
<https://res.acgnai.top>

## 语言选项
| 语言  |  中   |  日   |  英   |  韩   |
| :---: | :---: | :---: | :---: | :---: |
| 分割  | `zh`  | `jp`  | `en`  | `kr`  |

## 使用
```python
from modelscope.msdatasets import MsDataset

ds = MsDataset.load(
    "Genius-Society/wwTTS",
    subset_name="椿",  # 角色中文名
    split="zh",  # 选择语言
    cache_dir="./__pycache__",  # 数据集缓存位置
    trust_remote_code=True,
)

for i in ds:
    print(i)
```

### 打印结果示例
```txt
{'audio': {'path': '.\\__pycache__\\downloads\\extracted\\5a934ef4e80852cc58339623e45b15818254f14ba487826f6e19f3791593da93\\zh_vo_Character_chun_62_1.wav', 'array': array([-3.05175781e-05, -6.10351562e-05, -3.05175781e-05, ...,
        0.00000000e+00,  0.00000000e+00,  0.00000000e+00]), 'sampling_rate': 44100}, 'text': '碍事的东西……乖乖被绞碎吧！'}
{'audio': {'path': '.\\__pycache__\\downloads\\extracted\\5a934ef4e80852cc58339623e45b15818254f14ba487826f6e19f3791593da93\\zh_vo_Character_chun_19_28.wav', 'array': array([ 0.00000000e+00, -3.05175781e-05,  0.00000000e+00, ...,
       -1.52587891e-04, -3.05175781e-05, -6.10351562e-05]), 'sampling_rate': 44100}, 'text': '泰缇斯系统蕴藏的数据记录着世上的一切，无数的可能性都在其中涌动、旋转、诞生又
消亡。'}

...

{'audio': {'path': '.\\__pycache__\\downloads\\extracted\\5a934ef4e80852cc58339623e45b15818254f14ba487826f6e19f3791593da93\\zh_vo_Character_chun_42_1.wav', 'array': array([-3.05175781e-05, -6.10351562e-05, -3.05175781e-05, ...,
        6.10351562e-05,  0.00000000e+00, -1.22070312e-04]), 'sampling_rate': 44100}, 'text': '奇怪……胸口好闷，身体，有点不舒服……？'}
```

## 维护
:modelscope-code[]{type="git"}

## 镜像
<https://huggingface.co/datasets/Genius-Society/wwTTS>

## 致谢
 - <https://pan.ai-hobbyist.com>
 - <https://mc.kurogames.com>

<div style="display:none">