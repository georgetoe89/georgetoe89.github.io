---
title: WorkoutRecordFile
tags: 
- Workout
- StudyNotes
categories: 
- [StudyNotes, Workout]
author: George Gu
date: 2026-12-15 13:26:41
updated: 2026-12-15 13:26:41
img:
summary:
---

## 运动记录FIT文件

FIT(Flexible and Interoperable Data Transfer)文件是主流的运动记录APP通常都支持的一种运动记录文件格式，起源于Garmin公司。FIT文件的详细描述可以在[Garmin FIT SDK](https://developer.garmin.com/fit/overview/)中找到。

### 关于FIT文件格式

根据Garmin官方文档，FIT文件都拥有相同的二进制结构，包含：文件头、消息定义、消息体，以及2字节的 CRC 校验码。一份FIT文件由多条**记录（Record）**组成，这是FIT文件的主体内容；每条记录包含记录头 + 记录内容，其中记录头最高比特位区分两种头：普通头或压缩时间戳头。普通头定义接下来的消息是定义消息或数据消息，定义消息描述本地消息编号和映射到全局消息编号、字段列表、每个字段大小、基础类型；数据消息则是保存具体数据，其格式严格遵循前面定义消息规定的字段顺序、大小、类型。

FIT文件中有活动 ( Activity ), 会话 ( Session ), 圈 ( Lap )，数据记录 ( Record ), 训练计划 ( Workout ), 路径 ( Course ) 等概念。

活动指一次运动记录的主体，比如一次跑步、一次骑行，多日的长途骑行可以根据自己的需求算作一次活动。

会话是指一段连续运动的汇总摘要，例如多日长途骑行中的每日骑行数据。

圈通常是指绕圈运动中记录统计每一圈的运动表现，比如操场跑步中的每一圈、公路跑步或骑行时的每公里或每5公里。

数据记录则是时间序列采样点，按时间戳记录当前坐标、心率、速度等数据。

训练计划是指预先定义好的训练脚本，或者说训练任务模板，比如一次LSD的跑步训练课、间歇跑训练课等。

路径是导航路线文件，存储路径点、道路、拐点、标记点（兴趣点），用于手表等设备的导航。

activity 文件 → [session 汇总] → [lap 圈汇总] → [record 采样点序列]

对于日常运动记录及其数据分析，大多数运动APP都有所支持。如果运动APP对运动数据的分析达不到我们的需求，我们可以考虑导出相关运动数据到FIT文件，利用Python进行更加自由的、定制化的数据处理。

本文基于此目的，介绍如何使用Python读取FIT文件、解析FIT文件数据、进行数据可视化等操作。

Python中支持FIT文件解析的库有`fitparse`及其后续维护fork`fitdecode`、`python-fitparse`和`sweatpy`及其后续维护fork`chironpy`。

## fitdecode

### 安装

Python (>=3.6) 中安装fitdecode，输入以下命令即可：
```commandline
pip install fitdecode
```

### 基础用法

打开FIT文件: 

```python
with fitdecode.FitReader('file.fit') as fit:
    for frame in fit:
        # The yielded frame object is of one of the following types:
        # * fitdecode.FitHeader (FIT_FRAME_HEADER)
        # * fitdecode.FitDefinitionMessage (FIT_FRAME_DEFINITION)
        # * fitdecode.FitDataMessage (FIT_FRAME_DATA)
        # * fitdecode.FitCRC (FIT_FRAME_CRC)

        if frame.frame_type == fitdecode.FIT_FRAME_DATA:
            # Here, frame is a FitDataMessage object.
            # A FitDataMessage object contains decoded values that
            # are directly usable in your script logic.
            print(frame.name)

# or

fitfile = fitdecode.FitReader('file.fit')
```

更多具体用法见：[fitdecode](https://fitdecode.readthedocs.io/en/latest/)

## chironpy

chironpy 是一个用于分析耐力运动数据的 Python 库，其专长在于运动数据分析，支持从FIT文件、GPX文件、TCX文件加载数据，也可以从Strava加载数据。

其核心功能来自于 WorkoutData 类，该类以 pandas.DataFrame 为底层数据结构，提供了对运动数据的分析和可视化能力。核心特性有：

1. **多数据源统一数据结构**：支持读取 `.fit`、`.gpx`、`.tcx` 格式文件，也可接入 Strava API，输出标准化数据结构。
2. **封装 pandas.DataFrame**：可直接调用 pandas 的全部方法进行操作，包括plot等可视化方法。
3. **标准化字段列**：速度、功率、心率、踏频、海拔、距离、纬度、经度。详见[命名规范文档](https://chironpy.chironapp.com/features/nomenclature/)
4. **默认 1 赫兹重采样**：对运动数据做 1Hz 重采样，便于开展整洁的时间序列分析。
5. **内置运动指标计算**：最佳时间区间、最佳距离区间、爬升海拔、坡度。

### 安装

Python (>=3.10) 中安装chironpy，输入以下命令即可：
```commandline
pip install chironpy
```

### 基础用法

打开FIT文件: 

```python
from chironpy import WorkoutData

data = WorkoutData.from_file("path/to/file.fit")  # 从FIT文件加载数据
data = WorkoutData.from_strava(activity_id=1234567890, access_token="some access token")  # 从Strava加载数据
```

更多具体用法见：[chironpy](https://chironpy.chironapp.com/)