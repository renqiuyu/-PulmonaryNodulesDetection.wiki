## 实验
### 数据集
有3个数据集，分别叫DSB2017，LUNA16，还一个私有数据
解压好的都在5022本地
```
DSB2017：/home/rqy_local/data/DSB3
LUNA：/home/rqy_local/data/LUNA16
自己的：/home/rqy_local/data/raw_scans
```
### 实验步骤
1. 数据预处理，按照https://arxiv.org/abs/1711.08324 这篇文章的方法进行数据预处理，处理好的数据保存成npy
2. 训练Detector，LUNA数据是有肺结节标注的，但是DSB数据没有结节标注，这两个数据的任务都是预测是否患有肺癌，第一步是做肺结节检测
```
# 配置文件（数据目录等）
/home/rqy_local/codebase/DSB2017/training/config_training.py
# 训练script
/home/rqy_local/codebase/DSB2017/training/run_training.sh
```
3. 训练分类器，用检测到的框选出top5，生成feature，输出是否有肺癌
```
/home/rqy_local/codebase/DSB2017/training/run_training.sh
```
4.生成DSB结果，但没有论文里面的好，可以不用这个结果，自己搞测试集
```
/home/rqy_local/codebase/DSB2017/main.py
```