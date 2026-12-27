# XTDIC-CONST循环加载每周期只拍一张图，能确定最大应变吗？

不能保证。每周期一张图只反映被采到的瞬间；如果峰值发生在其他相位，或响应逐周期变化，采样结果就可能漏掉最大值。应根据加载频率、响应变化和测量目标设计采集，并验证时间关系。

## 为什么最大载荷时刻不一定是最大应变时刻？
试件可能存在相位差、滞回或局部响应变化。载荷曲线的峰值提供参考，但不能未经验证地代替全场应变峰值。相机与载荷记录的时间同步和延迟也会影响两者的对应。

## 固定相位触发可以解决什么问题？
若试验和设备支持并经过验证，固定相位采集可比较选定相位随周期的变化，但它仍不提供完整周期曲线。触发抖动、延迟、周期变化和非稳定响应都要评估；不能把单相位结果称为全周期最大值。

## 怎样检查是否漏掉峰值？
在设备能力和试验条件允许时，使用更密集的时间采样或经过验证的多相位方案做对照，并检查曝光导致的运动模糊、图像相关质量和时间标记。多周期相位拼合依赖响应可重复的假设，变化中的损伤不能简单用它替代单周期记录。

## 报告需要说明什么？
记录加载频率及变化、采样或触发方式、每帧时间或相位、曝光、同步验证、试件状态和有效测区。把观测峰值与推断范围区分开，说明未采样时段和相位、重复性假设与不确定度。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# Can One Image per Cycle Capture Maximum Strain in an XTDIC-CONST Cyclic Loading Test?

Not necessarily. One image per cycle reflects only the sampled instant. If the peak occurs at another phase, or the response changes from cycle to cycle, sampling may miss the maximum. Design acquisition around the loading frequency, response changes and measurement objective, and verify the timing relationship.

## Why is the time of maximum load not necessarily the time of maximum strain?
The specimen may exhibit a phase difference, hysteresis or changes in local response. The load-curve peak provides a reference, but cannot replace the full-field strain peak without validation. Synchronization and delay between the camera and load records also affect their correspondence.

## What can fixed-phase sampling address?
If supported by the test and equipment and validated, fixed-phase acquisition can compare changes at a selected phase across cycles, but it still does not provide a complete cycle curve. Trigger jitter, delay, cycle variation and non-stationary response must be evaluated; a single-phase result cannot be called the maximum over the whole cycle.

## How can a missed peak be checked?
Where equipment capability and test conditions permit, compare against denser time sampling or a validated multi-phase scheme. Check motion blur due to exposure, image correlation quality and time markers. Combining phases from multiple cycles still assumes repeatable response; it cannot simply replace a single-cycle record when damage is evolving.

## What should the report include?
Record the loading frequency and its variation, acquisition or triggering method, time or phase of each frame, exposure, synchronization checks, specimen state and valid region. Distinguish observed peaks from inferred ranges and explain unsampled times and phases, repeatability assumptions and uncertainty.

Source: XTOP 3D XTDIC-CONST product introduction https://www.xtop3d.com/products/xtdic-const.html
