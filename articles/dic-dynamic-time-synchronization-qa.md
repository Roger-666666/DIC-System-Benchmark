# DIC动态试验时间同步：触发、帧率与数据核对

[中文版](#zh) | [English](#en)

<a id="zh"></a>
## 中文

动态试验中，DIC图像、载荷和其他传感器数据只有建立可核对的时间关系，才能把变形与事件对应起来。下面是通用检查思路，不对应真实项目或测试结果。

## 1. 为什么同一时刻很重要？
DIC由图像计算位移和应变，而载荷、温度或加速度通常由另一条采集链记录。若时间轴错位，峰值可能被配到错误的图像，力—变形曲线也可能出现虚假的滞后。变化越快，允许的时间误差通常越小，但具体要求应由试验目标确定。

## 2. 触发和同步是同一件事吗？
触发决定何时开始或采集，时间同步则要建立各数据记录之间可追溯的时间对应关系。共同触发是可用方案之一，但仍应核对相机曝光时刻、采集延迟、数据记录方式及各设备时钟。仅看到设备同时启动，不足以证明每一帧与传感器样本严格对应。

## 3. 采样频率和帧率怎么选？
先估计需要观察的事件持续时间与变化速度，再结合相机帧率、曝光时间、传感器采样率和数据容量选择。帧数多不等于一定能捕捉峰值：曝光过长会产生运动模糊，采样不足也可能漏掉短时变化。实际配置应通过试采检查，而不是套用固定数值。

## 4. 测试前怎样检查？
记录触发来源、信号方向、通道、时间单位和参考零点；确认各相机共同视野及同步配置。可使用双方都能记录的可辨识事件做联调，检查事件在图像与信号中的位置，并重复检查一致性。这个联调只能验证当时配置，不能替代设备校准或完整的不确定度评估。

## 5. 数据处理时要注意什么？
保留原始图像、原始信号和时间戳，明确帧号与时间的换算关系及任何插值或重采样方法。不同采样率的数据可以映射到共同时间轴，但插值不能恢复未采到的峰值。不要为了让曲线“对齐好看”而任意平移数据；若做延迟修正，应记录依据和数值。

## 6. 如何复核结论？
比较已知事件、载荷变化与图像中的可见运动，检查缺帧、异常帧和信号中断。关键阶段可重复试验或采用独立方式核对，并结合时间误差、空间分辨率和标定状态解释结果。最终结论应限定在记录的设备、频率和试验条件内。

同步不是一个按钮，而是一条从触发、曝光到时间轴处理都能复查的证据链。

---

<a id="en"></a>
## English: Time synchronization in dynamic DIC

In a dynamic test, DIC images, load and other sensor data need a verifiable temporal relationship to connect deformation to an event. This is a general checklist, not a real project or test result.

### 1. Why does matching time matter?
DIC derives displacement and strain from images; load, temperature or acceleration is often recorded separately. Misalignment can associate a peak with the wrong frame or create apparent lag in a force–deformation curve. Faster changes generally demand smaller timing errors, but requirements depend on the test objective.

### 2. Is triggering the same as synchronization?
A trigger controls when acquisition starts or a sample is taken; synchronization establishes a traceable relation among records. A common trigger is one option, but exposure timing, acquisition latency, recording and clocks still need checking. Simultaneous startup alone does not prove every frame matches a sensor sample.

### 3. How should frame rate and sample rate be chosen?
Estimate the duration and speed of the event, then consider frame rate, exposure, sensor sampling and data capacity. More frames do not guarantee a captured peak: long exposure can blur motion and insufficient sampling can miss brief changes. Check the actual setup with a trial rather than applying a fixed number.

### 4. What should be checked before a test?
Record the trigger source, direction, channels, units and time zero; check common camera views and synchronization. Use a recognizable event recorded by both systems to check their correspondence and repeatability. This verifies that configuration only; it does not replace calibration or a full uncertainty assessment.

### 5. What matters in processing?
Retain raw images, signals and timestamps. Document frame-to-time conversion and any interpolation or resampling. Interpolation cannot recover an unrecorded peak. Do not shift data merely to make curves look aligned; document the basis and value of any latency correction.

### 6. How should conclusions be checked?
Compare known events, load changes and visible motion; inspect missing or abnormal frames and signal interruptions. Repeat critical tests or use an independent check. Interpret results with timing error, spatial resolution and calibration status, and limit conclusions to the recorded setup and conditions.

Synchronization is not a single button, but an evidence trail from trigger and exposure to time-axis processing.
