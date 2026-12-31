# DIC同时测量试件正反面：怎样区分膜应变与弯曲分量？

单面数字图像相关（DIC）记录的是可见表面相对于参考状态的变形。试件受拉时如果同时发生弯曲，一面读数可能偏大，另一面可能偏小。同步观察两面能提供更完整的证据，但两个云图不能直接相减：首先要对齐时间、位置、方向和应变定义。

以下以厚度近似均匀的薄板、同一材料方向的小应变为例。结果是对实测表面应变的分解；它不是自动求出的内部应力，也不能单凭两面数据证明厚度方向一定线性。

## 1. 先让两面“可比”

分别检查两套视场、标定、散斑、照明和相关质量。三维DIC通常需要每一面都被对应的双目相机可靠观察；不能假定一套双目天然覆盖两面。保证变形过程中目标与夹具不遮挡有效区域，按设备能力选择同步触发并检查各图像时间戳及丢帧。快变试验尤其要验证两面和载荷数据的相位差。

用试件几何特征或事先布置的参考标记建立共同材料坐标。对应点应位于初始厚度方向上相对的两面，而不是各自图像中看起来相同的像素。检查配准误差，并在同一材料方向提取同一种应变分量、参考帧和单位；反面相机坐标可能镜像或轴向相反，先转换到统一坐标，再确定拉伸为正的符号。比较相近的空间分辨率、应变计算窗口和有效区域，保留失效掩膜。

## 2. 在明确假设下分解

记对应位置正、反面的同向表面应变为 ε正、ε反。若小变形下厚度方向应变近似线性，且两点对应可靠，则中面膜应变估计为 (ε正 + ε反)/2；正面相对于中面的弯曲应变分量估计为 (ε正 - ε反)/2。其大小和符号依赖正反面及厚度方向约定。

例如 ε正 = +800 με、ε反 = -400 με，则膜应变估计为 +200 με，正面弯曲分量为 +600 με。若初始厚度 t = 2 mm 且上述线性假设适用，沿约定厚度正方向的曲率变化估计可写为 (ε正 - ε反)/t = 0.0006 mm⁻¹。此例仅说明计算，不是设备精度或验收阈值。

## 3. 用对照试验检查分解是否可信

先采集空载静态序列，分别评估两面噪声与漂移；用已知方向的小拉伸和受控弯曲检查坐标与符号。纯弯曲的理想对称试件可期望两面同向应变近似等大反号，但夹持偏心、材料和截面不对称都会改变结果。用独立应变计、引伸计或位移/曲率测量在相同区域和时刻对照，并说明量测长度与空间平均方式。

逐项扰动时间配对、两面位置匹配、点位及应变窗口，观察膜分量和差分分量的变化。由于差分可能放大两侧各自误差，比较结果应给出不确定度或重复性，而不是只展示漂亮的云图。缺失或低相关区域标为无效，不用插值把未测到的两面值当成证据。

## 4. 不要把模型结论当成直接测量

局部屈曲、裂纹、厚度变化、分层、塑性或大转动时，应变可能沿厚度非线性，也可能无法找到可靠的对应材料点。此时两面平均值仍可作为定义明确的表面统计量，但不能不加验证地称为真实中面应变或曲率；应结合截面观测、模型或独立测量重新评估。通过线性假设推得的零应变位置也不必等于零应力位置。

报告应记录设备与标定、同步方式和时间误差、正反面坐标转换、对应点及配准误差、厚度、参考帧、应变分量和窗口、有效区域、独立对照及模型适用条件。先分别展示两面实测结果，再展示估计的膜与弯曲分量，并标明无法判定的区域。

---

# Two-sided DIC: separating membrane and bending strain

Simultaneous measurements of both faces can provide more evidence than a single surface, but two color maps cannot simply be added or subtracted. First align time, position, direction and sign. The following decomposition concerns the same strain component in a common material direction, at corresponding locations, relative to the same reference state. It is not a direct measurement of internal stress or a proof that strain varies linearly through the thickness.

## 1. Make the two faces comparable

Check each system's field of view, calibration, focus, illumination and correlation quality separately. Stereo DIC commonly requires a camera pair for each face; the arrangement must leave all required views unobstructed. Use a common trigger or verify the timing offset independently, especially where strain changes rapidly.

Establish a shared material coordinate system using specimen geometry or stable reference features. Map corresponding points through the initial thickness direction, rather than matching pixels that merely look alike. Transform the back-face coordinates and strain tensor into the same basis before comparing signs. Record registration error, spatial resolution, strain window and valid area; retain masks for missing or poor-quality data.

## 2. Decompose only under stated assumptions

For a thin specimen with approximately linear strain through thickness, let the aligned surface strains in the same direction be e_front and e_back. The estimated mid-plane membrane strain is (e_front + e_back)/2; the front-face bending contribution relative to that plane is (e_front - e_back)/2. Magnitude and sign depend on the chosen face and thickness-direction convention.

For example, +800 microstrain on the front and -400 microstrain on the back give +200 microstrain membrane and +600 microstrain front-face bending contribution. With thickness 2 mm, the estimated strain gradient is 0.0006 per mm. This is an illustrative calculation, not an acceptance threshold.

## 3. Validate with controls

Acquire an unloaded static sequence to estimate noise and drift for each side. Check axes and signs with a known-direction small tensile load and a controlled bending case. Symmetric pure bending should yield approximately equal and opposite surface strains, but fixtures, geometry and material differences can prevent perfect symmetry. Compare with independent strain gauges, displacement measurements or a validated model, stating their spatial and temporal resolution.

Vary the time pairing, correspondence, point location and strain window within reasonable bounds to see how the mean and difference change. Uncertainty in both face measurements propagates into both results. Do not interpolate missing or failed regions into apparently valid paired values, and report uncertainty rather than only displaying a smooth map.

## 4. Do not present a model conclusion as a direct measurement

Local buckling, cracks, thickness changes, delamination or large plastic deformation can make the thickness profile nonlinear or make corresponding material points uncertain. The average remains a defined surface statistic, but it is not automatically the true mid-plane strain or curvature. Reassess with section observations, a model or independent measurements. A zero-strain location inferred by linear interpolation is not necessarily the stress neutral axis.

Record equipment and calibration, synchronization and timing error, the common coordinate transform, correspondence and registration error, thickness, reference state, strain component and window, valid area, controls and model limitations. Show the two measured surface results first, then the estimated membrane and bending contributions, marking regions where they cannot be determined.
