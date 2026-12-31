# DIC试件面外运动后逐渐失焦，测量还能用吗？有效工作深度的验证

双目DIC试验开始时散斑清楚，加载后试件却向相机靠近或远离。软件仍能输出彩色云图，并不等于整个行程都满足测量要求。光学景深只描述一定成像清晰度的范围；有效工作深度还取决于标定、散斑、遮挡、相关参数和项目容差，必须在实际配置下验证。

## 先分清现象和原因

面外运动会改变成像尺度、可见区域和立体重建条件，也可能使一侧或两侧散斑逐渐失焦。对比度下降、子区失配、有效点减少或局部应变噪声增加，都值得检查；但遮挡、反光、曝光变化和真实变形也可能产生类似现象。残差或相关系数可用于筛查，低残差和视觉清晰都不能单独证明位移、应变准确。

## 用受控刚体运动建立证据

在预计试件工作范围内，按实际镜头、光圈、工作距离、照明、曝光和双目布置完成标定并固定相机。用与试件表面成像尺度、散斑和方向相近的刚性平面靶，放在可独立测量位移的稳定移动装置上。明确移动方向相对于已标定坐标系的关系，先采参考图，再沿预期面外方向分步移动到两端并返回；每个位置静止采多帧，检查重复性。范围和步距按行程及风险确定，不以某个通用像素阈值替代项目要求。

对每个位置保留双相机原图，查看焦点、饱和、遮挡和共同可见面积；用相同参考帧、ROI、子区、步长及应变计算设置处理，统计有效点比例、残差分布和局部失效。将重建的刚体位移与独立位移测量比较，并检查靶上点间距离变化和本应接近零的刚体应变。必要时在视场中心与边缘、不同姿态或典型面内位移下重复；记录独立装置的不确定度、坐标变换和装夹稳定性。

## 怎样划定可用范围？
先根据试验目的定义验收量：例如位移误差、刚体表观应变、有效点比例及关键区域的局部失效，同时明确允许误差、比较方向和独立装置的不确定度。阈值应由项目精度预算、规范或验证方案事先确定，不能把某个相关系数或“画面看起来清楚”当作通用合格线。

从参考位置向两个方向分别检查各位置和重复试验。只有当关键区域的结果持续满足预设标准、没有不可接受的局部失效，且对往返和重复试验稳定时，才将其纳入经过验证的区间。边界附近应加密位置并留出安全余量；报告中同时给出两个方向的范围、步长、判据、装置不确定度和未覆盖区域。若某一方向先失效，不要假定范围对称，也不要外推到未测试的位置。

实际试件不仅平移，还可能旋转、变形、产生遮挡或反光；刚体试验不能证明所有载荷路径都可靠。应在预期姿态、表面和运动速度下补充代表性试验，并逐帧跟踪关键区域的图像、有效点和质量指标。必要时结合独立测量或已知载荷下的结果交叉核验；质量图是诊断证据，不是精度的唯一证明。

## 超出范围怎么办？

先确认支架、照明、表面散斑、曝光及遮挡，再考虑调整光圈、工作距离、镜头或视场。缩小光圈可能增加景深，却也可能降低通光量或带来衍射影响；曝光时间、噪声和运动模糊需要一起权衡。重新对焦或改变相机、镜头、光圈、位置等配置后，应按系统要求重新标定或验证，并重新测定有效区间；不能沿用旧配置的边界。

如果无法覆盖完整行程，可缩短单次测量范围、分阶段采集或改变布置，但阶段之间的坐标关系和连续性必须验证。已经越界的帧应标记为超出验证范围，不要只靠平滑、插值或重算把它们变成合格结果。

## 记录清单

保存双目原图、标定结果、相机与镜头配置、散斑样本、受控位移及其不确定度、处理参数、误差和有效点统计，以及边界处的失败示例。最终结论应表述为“在指定配置、表面、姿态、速度和判据下验证的工作区间”，而非设备在所有情况下的固定景深。实际使用中一旦配置或工况变化，就需要评估并重新验证。

---

# Validating working depth when a DIC specimen moves out of plane

A clear initial stereo image and a colourful result map do not prove that the whole travel meets the measurement requirement. Optical depth of field describes image sharpness; the valid working depth also depends on calibration, speckle, occlusion, correlation settings and the project's tolerance. Validate it for the actual configuration.

## Diagnose before attributing the cause

Out-of-plane motion changes image scale, visibility and stereo geometry and may defocus one or both views. Reduced contrast, subset failure, missing points or noisy strain warrant investigation. Occlusion, reflections, exposure changes and real deformation can produce similar symptoms. Residuals and correlation coefficients help screen data, but neither they nor visual sharpness alone prove displacement or strain accuracy.

## Build evidence with controlled rigid motion

Fix the optical setup, calibration, lighting, speckle pattern and analysis parameters as used in the test. Translate a rigid, well-speckled target through the expected depth range with a traceable independent displacement reference. At each depth acquire repeat images and evaluate valid-point coverage, correlation quality, displacement bias and repeatability, and apparent strain on the undeformed target. Include the center and edges of the region of interest, both travel directions if relevant, and enough intermediate positions to reveal the transition.

Set application-specific acceptance limits before testing, accounting for the reference instrument, alignment and uncertainty. The validated working depth is the continuous interval where all relevant criteria pass, not merely where the image looks sharp. Use a margin inside the observed boundary and do not extrapolate beyond tested positions. Repeat the check when optics, aperture, geometry, focus, exposure, calibration or correlation settings change.

## When the specimen leaves the validated range

Flag affected frames and regions; do not silently treat a colorful map as valid. Consider changing the optical geometry, reducing motion, choosing a suitable aperture and lighting, or dividing the test into validated stages. Refocusing changes the imaging configuration: recalibrate as needed and repeat the independent validation. Preserve the original images and document any change before comparing results across stages.

Record the camera and lens settings, calibration, test positions, independent reference and its uncertainty, thresholds, repeat measurements, coverage and boundaries. Report the range with its conditions and limits so users can judge whether it applies to their test.
