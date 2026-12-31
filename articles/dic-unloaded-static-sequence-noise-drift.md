# DIC空载静态序列怎么用？把短时噪声与长时漂移分开看

试验尚未加载，DIC位移曲线却慢慢偏离零；另一组数据则在零附近上下跳动。两者都可能出现在“静态”采集中，但并不意味着同一种问题。前者是时间趋势，后者是短时波动。只看第一帧和最后一帧，或者只报一个标准差，都可能漏掉关键现象。

空载静态序列可以为正式试验提供一条条件相关的基线：在尽量不改变真实试验布置的情况下连续采集，观察输出随时间和空间的变化。它不是设备全部精度的证明，也不能自动说明变化来自相机、支架还是试件。

## 先把“静止”变成可检查的条件

选稳定、适合成像的散斑目标，按正式试验的工作距离、视场、照明、曝光、采样频率和分析参数布置。固定相机、光源和目标，避免气流、桌面振动及线缆牵拉；检查散斑、饱和、遮挡和对焦。尽可能用独立位移或温度记录判断目标和支撑是否确实稳定。空载不等于没有运动：夹具松动、热膨胀或实验台变化都可能是真实位移。

记录设备开机、预热、标定、开始采集的时间，以及环境和目标温度。采集时长至少覆盖拟开展试验的关键时间尺度，并保留完整原始图像和时间戳。不要在序列中途改曝光或重新对焦；如果必须改变，就标记事件并分段，不能把两段直接当作同一条件。

## 两种时间尺度分别看

用固定参考帧、相同区域和参数处理整个序列，保留相关质量与无效点掩膜。选多个代表性区域：视场中心与边缘、预计敏感位置，以及有条件时的独立稳定区域。对位移和感兴趣的应变分量分别作曲线和场图，明确单位、坐标方向、应变窗口及空间平均方式。

短时波动可在若干较短窗口内计算均值或中位数以及标准差、分位范围等；同时报告窗口长度、帧数和有效点比例。长时趋势可比较各窗口的中位数与初始窗口之差、全程范围及随时间的变化。观察曲线是否单调、周期性或发生跳变，并与温度、照明和事件时间对照。时间相关的帧不是独立样本，不能仅靠增加帧数声称不确定度会按平方根下降。

场图同样重要：全场近似同向变化可能包含刚体运动或坐标系变化；局部梯度可能来自真实变形、成像或分析误差。它们只是排查线索，不是单凭图形就能定因。检查双目图像、重投影或相关质量及独立传感器，再有计划地一次只改变一个因素复测。

## 如何用于判定，而不是“修饰”结果

测试前根据测量目的和公差分配允许的基线波动、漂移及有效点比例，约定统计窗口和判定规则。若短时波动小但长时趋势已接近预算，长时间试验仍可能受限；若平均值稳定但局部波动很大，也不能只凭平均曲线通过。不要把任意一组数值当作通用阈值。

可以比较冷机与按既定流程预热后的独立重复序列；保持其他条件一致，再检查趋势是否改善。相关性不等于原因被证明。若基线超限，先排查支撑、温度、光照、标定和图像质量，必要时等待稳定、重新标定或调整方案，然后重新采集验证。

不应未经验证就从正式试验曲线中减去一条空载漂移曲线：正式试验与基线的热、机械和光学状态可能不同，真实变形也可能被一并抹掉。若采用补偿，需有独立验证、适用范围与残余不确定度，并保留补偿前结果。

## 结果记录

报告目标与支撑、相机和光源布置、标定及预热状态、环境、时长与采样、分析参数、参考帧、区域和掩膜；同时给出短时统计、长时趋势、场图、事件和重复结果。结论应限定在本次配置、环境与时间范围内。静态序列是排查和建立基线的起点，还需要已知位移、应变或其他独立参考以及重复试验，才能评价实际测量能力。

---

# Using an unloaded DIC sequence: separating short-term noise from long-term drift

Before loading, a DIC displacement curve may slowly move away from zero while individual observations fluctuate around it. Both can appear in a static acquisition, but they are not the same problem: one is a trend over time, the other short-term variation. Comparing only the first and last frames, or reporting a single standard deviation, can hide important behaviour.

An unloaded sequence provides a condition-specific baseline for the planned test. Acquire continuously without deliberately changing the setup, then examine the output in time and space. It is not proof of the entire system's accuracy, nor does it by itself identify the camera, fixture or specimen as the source of a change.

First make “still” testable. Choose a stable, suitable speckled target; set the working distance, field of view, lighting, exposure, sampling and analysis to match the test. Secure cameras, lights and target, avoid airflow and vibration, and check focus, saturation and lock settings. If possible, measure the target and support independently: an unloaded setup can still move or expand.

Record power-on, warm-up, calibration and acquisition times, plus ambient and target temperatures. Run for at least the important duration of the intended test and retain original images and timestamps. If lighting or focus must change, mark the event and segment the record rather than treating all segments as identical.

Process the whole sequence using one reference, ROI and parameter set; retain validity and correlation information. Inspect representative centre, edge, fixture and independent stable regions. Plot displacement and strain components over time with units, axes and spatial averaging defined. In short windows report centre and spread, percentiles and valid fraction with window length and frame count; for drift compare window medians, endpoints and the full curve. Time-correlated frames are not independent samples, so extra frames do not automatically reduce uncertainty by the square root of their count.

Spatial maps matter. Coherent motion may suggest rigid-body movement or coordinate changes; local anomalies may reflect real target deformation, imaging or correlation errors. These are clues, not a single-frame diagnosis. Compare images, quality maps and independent sensors, then change one factor at a time. Set allowable fluctuation, drift and valid fraction from the measurement purpose and tolerance before the test, and compare both local and full-field evidence.

Repeat the baseline after stabilization with other conditions unchanged and check whether it improves. Correlation is not causation. Do not subtract an unloaded drift directly from a loaded test without validation: the mechanical and optical states and true deformation can differ. If compensation is used, validate it independently, state its range and residual uncertainty, and retain the uncorrected results.

Report the target and support, camera and lighting, calibration and warm-up, environment, acquisition duration and sampling, analysis settings, reference, regions and valid fraction. Include short-term statistics, long-term trends, spatial maps, events and repeated results. Limit conclusions to those conditions; use known displacement, strain or other independent references and repeated tests to assess actual measurement capability.
