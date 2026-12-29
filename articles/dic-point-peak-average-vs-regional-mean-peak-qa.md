# DIC中先对每个点取峰值再平均，等于区域平均曲线的峰值吗？

一般不等于。前者允许不同位置在不同时刻达到各自峰值；后者先在每一时刻对同一区域求平均，再取这条平均曲线的峰值，表示某个时刻同时存在的区域平均水平。应根据分析目的选定顺序，不能互换。

## 一个简单例子
假设两个有效点在两个同步采样时刻的同一应变分量分别为 (1, 0) 和 (0, 1)，单位一致。每个点的采样峰值都是1，点峰值的平均是1；两时刻的区域平均都为0.5，因此区域平均曲线的采样峰值为0.5。两个点的峰值并未同时出现。

## 两个量分别回答什么问题？
区域平均曲线峰值描述规定区域在某一采样时刻的平均水平；点峰值的平均则汇总各点在所选时间窗内曾达到的峰值，不代表某一时刻的真实区域平均状态。比较时应统一应变分量、方向、正负号、时间窗及“峰值”是最大值还是绝对值最大值。

## 怎样确保比较有意义？
固定同一组有效点或采用明确的区域跟踪与权重，检查每帧有效覆盖和相关质量。遮挡、失相关或区域边界变化会改变参与平均的点，造成曲线变化；不要把缺失值当作零。采样、同步和丢帧影响捕获的峰值，插值不能证明未采样时刻的真实峰值。

## 如何复核与报告？
同时查看区域平均时间曲线、各点峰值及对应时刻，检查空间分辨率、应变计算和滤波设置，并结合重复或适当独立测量评估不确定度。报告区域定义、点集与权重、有效覆盖、采样时间窗、应变分量、峰值定义和计算顺序；接近判定边界时遵循适用的判定规则。

相关产品介绍：[新拓三维 XTDIC-CONST](https://www.xtop3d.com/products/xtdic-const.html) （本文讨论一般DIC数据分析原则，不代表产品具备特定区域峰值或统计功能。）

---

# In DIC, is the average of each point's peak equal to the peak of the regional mean curve?

Generally, no. The first allows different points to reach their peaks at different times. The second averages the same region at each time and then takes the peak of that mean curve, describing a simultaneous regional mean at one time. Choose the order for the analysis purpose; the quantities are not interchangeable.

## A simple example
Suppose the same strain component at two valid points is (1, 0) and (0, 1) at two synchronized sampling times, using consistent units. Each point's sampled peak is 1, so the average of point peaks is 1. The regional mean is 0.5 at both times, so its sampled peak is 0.5. The two point peaks did not occur simultaneously.

## What does each quantity answer?
The peak of the regional mean curve describes the mean level in a specified region at a sampled time. The average of point peaks summarizes values each point reached within the selected window; it does not represent a real regional mean at one instant. Align the strain component, direction, sign, time window and definition of peak, such as maximum or maximum absolute value.

## How can the comparison be made meaningful?
Use a fixed set of valid points or explicit region tracking and weights, and check valid coverage and correlation quality in each frame. Occlusion, correlation loss or changing boundaries can alter the points in the mean and change the curve; do not treat missing values as zero. Sampling, synchronization and dropped frames affect captured peaks; interpolation cannot prove the true peak at an unsampled time.

## How should the results be checked and reported?
Review the regional mean time curve, point peaks and their times together. Check spatial resolution, strain calculation and filtering, and use repeats or a suitable independent measurement to assess uncertainty. Record the region, point set and weights, valid coverage, sampling window, strain component, peak definition and order of operations. Near a decision limit, follow the applicable decision rule.

Related product information: [XTDIC-CONST](https://www.xtop3d.com/products/xtdic-const.html). This article discusses general DIC analysis principles; it does not claim specific regional peak or statistical features for the product.
