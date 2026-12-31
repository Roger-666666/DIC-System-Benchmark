# DIC与声发射如何对照？从共同时间轴到事件前后的变形证据

试样加载过程中，声发射系统可能先记录到一串瞬态信号，而DIC应变图在相邻帧才出现局部变化。两者能否对应？答案不是简单地把曲线叠在一起：声发射记录的是传播到传感器的弹性波，DIC从图像相关得到表面位移及由位移计算的应变。它们观察的物理量、时间尺度和空间范围都不同。

## 一、先定义要回答的问题

例如：某次声发射事件前后，试样可见表面是否出现可分辨的局部位移或应变变化？这与“每个声发射事件都对应一条可见裂纹”不同。摩擦、夹具滑动和环境噪声也可能产生信号；表面以外的损伤或小于DIC分辨能力的变化未必能在应变图上看到。反过来，平滑的变形也不一定伴随可检测的声发射。

## 二、建立共同时间轴，而不是只对齐文件起点

优先使用两套设备支持的共同硬件触发或可记录的同步脉冲，同时保存实际触发记录、相机帧时间戳和声发射采集时间。确认时间戳表示曝光开始、中点还是其他时刻；核对触发延迟、曝光时长、丢帧和两台相机同步情况。若设备各自使用时钟，试验前后及过程中记录多个共同事件，可检查固定偏移和时钟漂移；只有起始脉冲无法证明长试验全程同步。

声发射的到达时间还包括波从源到传感器的传播时间，以及采集和事件提取所引入的延迟。不应把某通道的首次越阈时刻直接当成损伤发生的精确时间。能可靠估计传播延迟时记录方法与不确定度；不能估计时保留时间区间，不要假装精准对齐。

## 三、用帧区间看事件前后，而不是寻找“同一瞬间”

若DIC帧率为100帧/秒，相邻帧名义间隔约10毫秒。一个远短于该间隔的声发射事件可能落在两帧之间；即使时间戳完全对齐，也不能从这两张图恢复中间的瞬态过程。曝光期间物体若运动明显还可能模糊，需按实际速度、曝光和目标空间分辨能力验证。提高帧率也要兼顾曝光、光照、数据量与相关质量。

实操时先定位事件所在的时间区间，再选取确认质量合格的事件前、后帧，比较同一参考系下的位移场、局部ROI平均应变或经定义的虚拟引伸计变化。保留原始图像和相关质量图，检查散斑、遮挡、失焦及饱和。若差值与静态噪声或重复性同量级，应报告“未分辨出变化”，而不是断言没有损伤。

## 四、空间对照要带着误差范围

多传感器声发射定位依赖传感器位置、耦合、波速模型和到时拾取；材料各向异性、边界反射或路径变化都可能使定位偏离。先在试验几何和传感器布置下用已知位置的模拟源或控制事件检验定位误差，但模拟源不能替代真实损伤源的一切传播特性。

将声发射定位坐标与DIC表面坐标转换到同一试样坐标系，记录坐标原点、方向、标定和对应点。比较事件位置的误差区域与DIC热点区域是否重叠，而不是只看两个点是否重合。DIC只看到相机可观测表面；内部事件投影到表面时尤其不能把接近等同于因果关系。

## 五、一套可复核的流程

试验前确定感兴趣的时间和空间尺度，布置相机与声发射传感器，避免传感器遮挡目标区域；固定曝光、光照、散斑和数据记录设置。用共同脉冲核对时间偏移与漂移，做静态图像序列估计DIC噪声，并在实际布置下检查声发射背景及定位能力。

加载时同步保存力、位移、原始图像、帧时间戳、声发射波形或事件记录及同步信号，不要只保存最终云图和事件计数。对候选事件检查波形、通道到时与夹具状态，排查摩擦和外界干扰；再找有效的前后图像，比较预先定义的区域及其不确定度。用重复试验、不同载荷阶段或独立观察交叉验证。若时间窗口过宽、定位误差过大或图像质量不足，明确标注“无法建立对应”，不要用插值制造证据。

## 六、报告什么

除设备型号和设置外，报告采样率、曝光、帧率与丢帧、事件检测条件、同步方法、估计的时间偏差及误差范围、传感器位置与波速假设、DIC子区和应变计算设置、ROI和质量筛选方法。给出事件时间区间、前后帧编号、相应力值及变化量，并同时展示原图、质量图和事件波形。

结论应区分“时间上相近”“空间上相容”和“有独立证据支持关联”。声发射帮助发现值得回看的时段，DIC提供可见表面上的变形证据；两者相互补充，但任何一方都不能单独证明另一方的微观机理。

---

# Comparing DIC and Acoustic Emission: A Common Timeline and Deformation Evidence Around Events

DIC shows surface displacement and strain over image frames; acoustic emission (AE) records transient elastic waves. Their outputs have different spatial and temporal resolution. A coincidence is evidence to investigate, not proof that a particular AE hit caused a particular strain feature.

## 1. Define the question first

Decide whether to compare event activity with a strain concentration, find when a visible feature develops, or examine an AE location near suspected damage. Do not assume one-to-one correspondence: friction, fixtures and electrical noise can generate hits, while subsurface activity may not appear in the DIC field.

## 2. Establish a common time base

Record a shared trigger or measurable synchronization signal in both systems where possible. Document image exposure timestamp conventions, AE trigger definition, channel delays and processing latency. Check offset and drift over the entire test; retain raw timestamps, the mapping to the common axis and its uncertainty.

## 3. Compare intervals, not falsely precise instants

An AE hit can be much shorter than an exposure or frame interval. Map its time and synchronization uncertainty to the exposure interval and adjacent frames; compare deformation before and after the event cluster. Consider frame rate, exposure averaging, reference choice and correlation quality. Do not claim a causal sequence that the timing cannot resolve.

## 4. Compare regions with uncertainty

AE localization depends on sensor geometry, coupling, wave speed, anisotropy and arrival-time picking. Register its uncertainty to specimen coordinates. DIC observes the visible surface; compare evolving regions rather than just plotted points. A match is not proof of a shared source, and no surface response does not rule out subsurface activity.

## 5. A reproducible workflow and record

Establish the coordinate system, sensor positions, field of view and speckle quality; verify synchronization and collect a baseline. Retain load, images and AE records. Map candidate clusters to bounded frame intervals and inspect displacement, strain and correlation before and after them, including possible fixture noise. Record exposure, triggers, offsets and drift, DIC settings, AE thresholds and localization assumptions, masks and processing versions. Report coincidences with their limits, not a mechanism inferred from either modality alone.
