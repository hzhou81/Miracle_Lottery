# 双色球+大乐透+七乐彩彩票AI预测

基于 LSTM+CRF 序列模型的彩票预测工具，支持双色球(SSQ)、大乐透(DLT)和七乐彩(QLC)的数据获取、模型训练和结果预测。

---

## 项目概述

本项目的核心是基于**双向LSTM+CRF**的序列模型：
- 将红球序列整体作为一个序列模型看待，引入 CRF 层保证预测号码不重复且符合序列依赖关系
- 蓝球使用单层LSTM（双色球）或LSTM+CRF（大乐透）进行预测
- 使用 `tf.compat.v1` 接口在 TensorFlow 2.x 中以 1.x 模式运行

---

## 特性

- **多彩种支持**: 双色球(SSQ)、大乐透(DLT)、七乐彩(QLC)
- **概率输出**: 预测时输出每个号码的命中概率分布
- **复式预测**: 自动生成多种复式投注方案
- **模型评估**: 训练时自动评估模型在测试集上的命中准确率
- **GitHub Actions 自动化**: 按开奖日自动运行

---

## 安装依赖

1. 安装 Anaconda（参考 [知乎教程](https://zhuanlan.zhihu.com/p/32925500)）

2. 创建 conda 环境：
   ```
   conda create -n lottery python=3.8
   conda activate lottery
   ```

3. 安装依赖：
   ```
   pip install -r requirements.txt
   ```

---

## 使用说明

### 1. 获取数据

```
python get_data.py --name ssq   # 双色球
python get_data.py --name dlt   # 大乐透
python get_data.py --name qlc   # 七乐彩
```

数据来源：
- 双色球：http://datachart.500.com/ssq/history/newinc/history.php
- 大乐透：http://datachart.500.com/dlt/history/newinc/history.php
- 七乐彩：http://datachart.500.com/qlc/history/newinc/history.php

### 2. 训练模型

```
python run_train_model.py --name ssq --train_test_split 0.8
python run_train_model.py --name dlt --train_test_split 0.8
python run_train_model.py --name qlc --train_test_split 0.8
```

- 先训练红球模型（LSTM+CRF），再训练蓝球模型
- 模型参数和超参数在 `config.py` 中配置
- 训练完成后自动在测试集上进行评估，输出每期命中球数分布

### 3. 预测

```
python run_predict.py --name ssq   # 双色球
python run_predict.py --name dlt   # 大乐透
python run_predict.py --name qlc   # 七乐彩
```

预测输出包括：
- ✅ **单注预测**: 标准 1 注号码
- 📊 **概率分布**: 每个位置上各号码的命中概率
- 🎯 **复式方案**:
  - 双色球：篮球复式2注、全蓝复式16注
  - 大乐透：后区复式(5+3)3注、(5+4)6注
  - 七乐彩：基本号8码复式、全复式(8+2)

### 4. Google Colab 一键运行

不想配置本地环境，可以用 `Miracle_Lottery_Colab.ipynb` —— 把获取数据、训练、预测三步整合进同一个 notebook：

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hzhou81/Miracle_Lottery/blob/main/Miracle_Lottery_Colab.ipynb)

- 打开后从上到下依次运行单元格即可，无需在本地安装任何依赖
- Colab 默认是 Python 3.13 + TensorFlow 2.21（Keras 3），不支持本项目的 `tensorflow-addons`（CRF）和 `tf.compat.v1` 图模式；
  notebook 会自动用 [uv](https://docs.astral.sh/uv/) 创建 **Python 3.10 + TensorFlow 2.15.1 + tensorflow-addons 0.23.0** 的隔离环境，
  三个脚本**原样**在该环境中以子进程运行（不修改 Colab 自带环境，也不改动仓库里的任何 `.py`）
- `data/`、`model/` 不在仓库里：可直接在 Colab 上重新训练（步骤②），或上传本地打包的 `model/` + `data/` zip（notebook 内有对应单元格）
- 首次运行需下载约 500MB 依赖（约 2~5 分钟），CPU 训练约 3~10 分钟

---

## GitHub Actions 自动运行

本项目配置了自动工作流 `.github/workflows/daily_prediction.yml`，按开奖日自动运行：

- **双色球** (SSQ): 每周**二、四、日** 23:59 UTC 触发
- **大乐透** (DLT): 每周**一、三、六** 23:59 UTC 触发
- **七乐彩** (QLC): 每周**一、三、五** 23:59 UTC 触发
- **手动触发**: 进入 Actions → "Daily Lottery Prediction" → Run workflow

预测结果会：
- 更新到 `README.md` 底部
- 上传为 GitHub Artifacts（`lottery-predictions`）

---

## 项目结构

```
Miracle_Lottery/
├── config.py              # 模型参数和路径配置
├── get_data.py            # 数据爬取
├── modeling.py            # LSTM+CRF / LSTM 模型定义
├── run_train_model.py     # 模型训练与评估
├── run_predict.py         # 预测执行（含概率输出和复式方案）
├── Miracle_Lottery_Colab.ipynb  # Google Colab 一键运行（数据/训练/预测）
├── requirements.txt       # Python 依赖
├── data/
│   ├── ssq/               # 双色球训练数据
│   ├── dlt/               # 大乐透训练数据
│   └── qlc/               # 七乐彩训练数据
├── model/                 # 训练好的模型文件
└── .github/workflows/     # GitHub Actions 工作流
```

---

## 配置说明

所有模型参数集中在 `config.py`：

| 参数 | 双色球 | 大乐透 | 七乐彩 | 说明 |
|------|--------|--------|--------|------|
| 红球范围 | 1-33 | 1-35 | 1-30 | |
| 蓝球范围 | 1-16 | 1-12 | 1-30 | |
| 红球序列长度 | 6 | 5 | 7 | |
| 蓝球序列长度 | 1 | 2 | 1 | |
| 窗口大小 | 5 | 5 | 5 | 用最近 N 期预测下一期 |

---

## 致谢

欢迎加入QQ群讨论
![avatar](img/qq.jpg)

如果这个程序帮你赚到了钱，请扫码支持一下开发者
![avatar](img/alipay.png)


## Latest Prediction Results



QLC (七乐彩) Prediction Results:
===============================
2026-10-22 03:24:37.739 | INFO     | __main__:run:349 - 【七乐彩】预测期号：26122
2026-10-22 03:24:39.179 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②④⑤⑥⑧㉑㉙：⑨}，金额2元

=== Lottery Prediction Summary ===
Date: Tue Dec 29 13:25:26 CST 2026

SSQ (双色球) Prediction Results:
================================
2026-12-29 05:25:12.512 +00:00 | INFO     | __main__:run:349 - 【双色球】预测期号：26150
2026-12-29 05:25:13.370 +00:00 | INFO     | __main__:run:420 - 预测结果：双色球1注:{②⑭㉒㉖㉙㉚：⑮}，金额2元

DLT (大乐透) Prediction Results:
===============================
2026-12-29 05:25:18.769 +00:00 | INFO     | __main__:run:349 - 【大乐透】预测期号：26150
2026-12-29 05:25:19.861 +00:00 | INFO     | __main__:run:420 - 预测结果：大乐透1注:{③㉙㉚㉝㉟：①②}，金额2元

QLC (七乐彩) Prediction Results:
===============================
2026-12-29 05:25:24.677 +00:00 | INFO     | __main__:run:349 - 【七乐彩】预测期号：26151
2026-12-29 05:25:25.606 +00:00 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②④⑥⑲⑳㉑㉙：⑨}，金额2元

=== Lottery Prediction Summary ===
Date: Tue Dec 29 13:59:57 CST 2026

SSQ (双色球) Prediction Results:
================================
2026-12-29 05:59:41.573 +00:00 | INFO     | __main__:run:349 - 【双色球】预测期号：26150
2026-12-29 05:59:42.733 +00:00 | INFO     | __main__:run:420 - 预测结果：双色球1注:{①②㉒㉖㉗㉚：⑥}，金额2元

DLT (大乐透) Prediction Results:
===============================
2026-12-29 05:59:49.056 +00:00 | INFO     | __main__:run:349 - 【大乐透】预测期号：26150
2026-12-29 05:59:50.475 +00:00 | INFO     | __main__:run:420 - 预测结果：大乐透1注:{⑦⑩㉝㉞㉟：①⑦}，金额2元

QLC (七乐彩) Prediction Results:
===============================
2026-12-29 05:59:55.840 +00:00 | INFO     | __main__:run:349 - 【七乐彩】预测期号：26151
2026-12-29 05:59:57.055 +00:00 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②④⑤⑦㉔㉕㉗：⑨}，金额2元

=== Lottery Prediction Summary ===
Date: Wed Dec 30 13:33:25 CST 2026

SSQ (双色球) Prediction Results:
================================
2026-12-30 05:33:10.491 +00:00 | INFO     | __main__:run:349 - 【双色球】预测期号：26151
2026-12-30 05:33:11.537 +00:00 | INFO     | __main__:run:420 - 预测结果：双色球1注:{①⑳㉒㉖㉗㉚：①}，金额2元

DLT (大乐透) Prediction Results:
===============================
2026-12-30 05:33:17.391 +00:00 | INFO     | __main__:run:349 - 【大乐透】预测期号：26150
2026-12-30 05:33:18.662 +00:00 | INFO     | __main__:run:420 - 预测结果：大乐透1注:{③㉙㉚㉜㉝：①②}，金额2元

QLC (七乐彩) Prediction Results:
===============================
2026-12-30 05:33:24.048 +00:00 | INFO     | __main__:run:349 - 【七乐彩】预测期号：26151
2026-12-30 05:33:25.150 +00:00 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②④⑤⑲⑳㉑㉕：⑨}，金额2元

=== Lottery Prediction Summary ===
Date: Thu Dec 31 12:31:42 CST 2026

SSQ (双色球) Prediction Results:
================================
2026-12-31 04:31:26.258 +00:00 | INFO     | __main__:run:349 - 【双色球】预测期号：26151
2026-12-31 04:31:27.307 +00:00 | INFO     | __main__:run:420 - 预测结果：双色球1注:{①④㉔㉖㉙㉚：⑮}，金额2元

DLT (大乐透) Prediction Results:
===============================
2026-12-31 04:31:34.061 +00:00 | INFO     | __main__:run:349 - 【大乐透】预测期号：26151
2026-12-31 04:31:35.375 +00:00 | INFO     | __main__:run:420 - 预测结果：大乐透1注:{①⑧㉚㉝㉟：①②}，金额2元

QLC (七乐彩) Prediction Results:
===============================
2026-12-31 04:31:41.057 +00:00 | INFO     | __main__:run:349 - 【七乐彩】预测期号：26152
2026-12-31 04:31:42.195 +00:00 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②④⑥⑱⑳㉑㉙：⑨}，金额2元

=== Lottery Prediction Summary ===
Date: Thu Dec 31 13:04:54 CST 2026

SSQ (双色球) Prediction Results:
================================
2026-12-31 05:04:37.765 +00:00 | INFO     | __main__:run:349 - 【双色球】预测期号：26151
2026-12-31 05:04:38.924 +00:00 | INFO     | __main__:run:420 - 预测结果：双色球1注:{①③㉒㉖㉗㉚：①}，金额2元

DLT (大乐透) Prediction Results:
===============================
2026-12-31 05:04:45.645 +00:00 | INFO     | __main__:run:349 - 【大乐透】预测期号：26151
2026-12-31 05:04:47.070 +00:00 | INFO     | __main__:run:420 - 预测结果：大乐透1注:{②③㉙㉚㉝：①②}，金额2元

QLC (七乐彩) Prediction Results:
===============================
2026-12-31 05:04:52.954 +00:00 | INFO     | __main__:run:349 - 【七乐彩】预测期号：26152
2026-12-31 05:04:54.249 +00:00 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②③⑥⑦㉔㉕㉗：⑨}，金额2元

=== Lottery Prediction Summary ===
Date: Sat Jan  2 12:56:04 CST 2027

SSQ (双色球) Prediction Results:
================================
2027-01-02 04:55:48.763 +00:00 | INFO     | __main__:run:349 - 【双色球】预测期号：26152
2027-01-02 04:55:49.855 +00:00 | INFO     | __main__:run:420 - 预测结果：双色球1注:{①⑳㉒㉖㉜㉝：②}，金额2元

DLT (大乐透) Prediction Results:
===============================
2027-01-02 04:55:56.211 +00:00 | INFO     | __main__:run:349 - 【大乐透】预测期号：26151
2027-01-02 04:55:57.549 +00:00 | INFO     | __main__:run:420 - 预测结果：大乐透1注:{⑬㉒㉚㉝㉟：①②}，金额2元

QLC (七乐彩) Prediction Results:
===============================
2027-01-02 04:56:03.090 +00:00 | INFO     | __main__:run:349 - 【七乐彩】预测期号：27002
2027-01-02 04:56:04.270 +00:00 | INFO     | __main__:run:420 - 预测结果：七乐彩1注:{②③⑥⑦㉔㉕㉗：⑨}，金额2元

