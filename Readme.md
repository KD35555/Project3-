
# Project 3: 鸢尾花数据分类与可视化 (Iris Data Classification and Visualization)

本实验利用 Python 机器学习库（Scikit-learn）对鸢尾花数据集进行分类分析，并通过 Matplotlib 和 Seaborn 实现从二维到三维的数据可视化。

## 🛠️ 环境配置 (Prerequisites)

本项目基于 Python 3 开发。为了确保代码能够顺利运行，请安装以下必要的依赖库。

**依赖库列表：**
* `numpy`: 数值计算
* `pandas`: 数据处理
* `matplotlib`: 基础绘图 (2D/3D)
* `seaborn`: 统计绘图
* `scikit-learn`: 机器学习算法
* `plotly`: 交互式绘图

**安装命令：**

你可以使用 `pip` 一键安装所有依赖：

```bash
pip install numpy pandas matplotlib seaborn scikit-learn plotly
````

-----

## 📂 文件说明 (File Structure)

本项目包含以下 5 个 Python 脚本，分别对应实验报告中的不同任务环节：

  * **`data_preview.py`**

      * **对应任务**: Data Exploration
      * **功能**: 数据预处理、绘制特征分布箱线图及交互式散点矩阵图。

  * **`classifier2d.py`**

      * **对应任务**: Task 1
      * **功能**: 实现逻辑回归多分类，绘制 **2D 决策边界** 及各类别概率热力图。

  * **`task2.py`**

      * **对应任务**: Task 2
      * **功能**: 基于线性 SVM，在三维空间中绘制 **决策超平面 (Decision Hyperplane)**。

  * **`task3.py`**

      * **对应任务**: Task 3
      * **功能**: 基于逻辑回归，在三维空间中绘制 **概率曲面 (Probability Map)**。

  * **`task4.py`**

      * **对应任务**: Task 4 (Bonus)
      * **功能**: **进阶可视化**：融合了 3D 决策平面与概率热力图，并标记了支持向量。

-----

## 🚀 运行指南 (How to Run)

请按照以下顺序运行脚本以复现结果：

### 1\. 数据探索

查看数据分布情况：

```bash
python data_preview.py
```

### 2\. 二维分类可视化 (Task 1)

查看二维平面下的分类效果：

```bash
python classifier2d.py
```

### 3\. 三维决策平面 (Task 2)

查看 SVM 在三维空间中的线性分割平面：

```bash
python task2.py
```

### 4\. 三维概率曲面 (Task 3)

查看概率随特征变化的趋势：

```bash
python task3.py
```

### 5\. 进阶融合可视化 (Task 4 Bonus)

查看最终的综合可视化结果（带支持向量）：

```bash
python task4.py
```

-----

## 📝 注意事项

1.  **交互操作**: 所有 3D 图表均支持鼠标**左键拖拽旋转**，**右键拖拽缩放**。
2.  **Plotly 图表**: `data_preview.py` 生成的图表会自动调用浏览器打开。

<!-- end list -->

```
```