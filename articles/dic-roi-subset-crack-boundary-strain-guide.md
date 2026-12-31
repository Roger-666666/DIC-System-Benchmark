# DIC应变云图边缘为什么容易出错？ROI、子区与裂纹边界的选取方法

数字图像相关（DIC）把散斑图像中的局部纹理与变形后的图像匹配，再由位移场计算应变。试件边缘、孔边、夹具附近或裂纹两侧常出现颜色突变：它可能是真实的应变集中，也可能是计算窗口跨过了不连续区域。只看云图最亮的点，无法区分两者。

## ROI不是计算窗口的边界

感兴趣区域（ROI）限定要分析的区域，但每个结果点通常依赖其周围一块子区（subset）的纹理。点中心在试件内，并不意味着整个子区都在有效散斑内。如果子区包含背景、夹具、反光或遮挡，匹配可能失败，也可能给出看似连续却不可靠的位移。

例如，理想的31×31像素方形子区从中心向每侧延伸约15像素。这个数字只是检查子区覆盖范围的起点：插值、形函数、软件的边界策略和后续应变拟合窗口都可能需要更大的有效邻域。应在软件中核对实际规则，不要把15像素当成通用安全距离。

## 应变窗口往往比子区影响更远

应变通常由邻近位移的变化估计。即使边缘点的位移可计算，拟合或滤波窗口仍可能跨越边界，造成平滑、偏差或缺失。步长决定结果点间距，不等于独立空间分辨率；更密的点并不会自动恢复被大窗口平均掉的局部峰值。

做对比时，应同时记录子区大小、步长、应变计算方法和窗口，并按当前标定尺度估计它们对应的试件表面长度。不同视场、相机距离或曲面位置下，像素与实际长度的对应关系可能变化；三维DIC宜按重建表面检查，而不是只在一张图上换算。

## 裂纹和孔边：不要让窗口跨过去

裂纹打开后，两侧不再满足连续变形假设。跨裂纹的子区或应变窗口可能把两侧位移混在一起，产生无意义的高应变或平滑带。应结合原始图像、有效点及裂纹随时间的位置，分开定义两侧区域，并按软件支持的方式更新掩膜或分区。裂尖附近的真实集中也可能因窗口平均而被低估；掩膜不是证明裂尖处应变准确的工具。

若目标是裂纹张开量，可在两侧选择具备有效散斑的对应位置，比较相对位移，并说明取点距离、方向、基准帧及不确定度。不要把裂纹空隙上的插值应变当作材料应变。对孔边和自由边同样要检查子区与应变邻域是否越界，同时保留足够区域观察真实梯度。

## 一套可复核的操作

1. 拍摄前评估视场、像素尺度和目标梯度的物理尺寸；让散斑在两台相机中都有足够对比度和可见性。三维DIC要检查双目共同可见区域及加载过程中可能出现的遮挡。
2. 在参考图像上以有效散斑划定ROI，排除背景、夹具、强反光和已知不连续处。检查子区实际覆盖，再检查更大的应变邻域；必要时给边界留出余量，而不是只看点中心。
3. 先做静止图像或适当的低载检查，观察相关质量、无效点和位移噪声；再对加载序列逐帧核对边界、遮挡与裂纹演化。相关质量指标有助于筛查，但不能单独证明应变正确。
4. 在保持图像和ROI条件一致时，比较几组合理的子区及应变窗口。记录峰值、其位置、有效点范围和沿线曲线的变化；若结论对参数很敏感，应报告这种敏感性，不要挑选最漂亮的云图。
5. 用独立方法或参考区域复核关键结果，例如引伸计、应变计或已知工况。对比前统一坐标方向、测量位置和有效标距，避免把不同空间平均尺度的数值直接当作矛盾。

## 设备与报告要点

选设备时，不只比较相机像素和帧率，还要核对视场内的实际像素尺度、双目可见角度、镜头与照明、同步能力以及软件对掩膜和应变窗口的处理。报告应保留参考帧、标定状态、ROI及掩膜、子区、步长、应变窗口、无效区域和验证方式。边界附近的结果能否用于判定，应由具体试验、误差评估和适用标准共同决定。

---

# Why DIC strain maps can mislead near boundaries

DIC matches texture in a subset around each calculation point to estimate displacement. Strain is derived from spatial gradients, often with an additional fitting window. Near an edge, hole, fixture or crack, the support may cross an invalid region or mix different motions. A colored peak can therefore reflect processing rather than material strain.

## Valid support and settings

Draw the ROI on material and exclude background, fixtures, glare, occlusion and poor texture. Reserve an inward margin: subset half-width is a starting check, but the strain window can require more. The exclusion depends on the implementation; inspect its validity mask and documentation. Do not treat one pixel count as universal.

Larger subsets contain more texture but average over a wider region; smaller ones can resolve finer features but are more noise-sensitive. Step size sets output spacing, not independent spatial resolution. Distinguish subset, step and strain window.

## Cracks and discontinuities

A subset spanning two crack faces mixes different motions and can fail or create a false band. Track growth frame by frame, mask the opening and analyze the sides separately where supported. Do not interpret a smooth bridge across invalid data as measured continuity. Assess resolution and correlation near the tip before quantitative claims.

## Checks and reporting

Check focus, exposure and speckle in both images, and inspect correlation quality and invalid points alongside strain. Repeat a static or rigid-body test to estimate noise. Compare interior and boundary regions, and vary subset and strain window one at a time; report sensitivity rather than selecting the prettiest map. Compare displacement profiles and independent measurements when appropriate.

Record calibration, image scale, reference frame, ROI and exclusions, subset, step, strain method and window, validity criteria and margin. Show invalid areas rather than silently filling them. The margin is experiment- and implementation-dependent; this is a checking workflow, not a universal acceptance threshold.
