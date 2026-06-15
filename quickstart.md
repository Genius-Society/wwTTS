## 数据集: Genius-Society/wwTTS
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