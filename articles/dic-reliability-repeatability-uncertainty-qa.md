# DIC结果可靠性：重复性与不确定度 / DIC Reliability: Repeatability and Uncertainty

## 中文

DIC能给出全场位移和应变，但图像上有清晰云图并不等于结果已经可靠。评估应从测量任务、参考状态和采集条件出发，分别检查随机波动与可能的系统偏差。

## 1. 重复性好就代表准确吗？

不一定。相同条件下多次结果接近，只说明该条件下离散较小；共同的标定偏差、参考状态错误或模型假设仍可能让结果整体偏离。重复性与相对于可追溯参考的偏差需要分别评估。

## 2. 怎样做零位移或静态噪声检查？

保持试件和相机稳定，采集一组不施加载荷的图像，按正式试验的曝光、子区、步长和滤波设置处理。检查感兴趣区域的位移与应变分布及波动，并留意边缘、遮挡和失相关区域。它能帮助识别噪声，却不能覆盖加载时的全部误差。

## 3. 标定应该检查什么？

按设备要求完成标定，并检查标定板状态、视角覆盖、焦距和工作距离。记录标定质量指标，但不要只凭一个指标判定全部精度。相机、镜头或工作距离变化后，应重新评估是否需要标定；正式试验前后可用适当参考物做独立核验。

## 4. 为什么子区、步长和滤波会影响结果？

子区偏小可能更易受噪声影响，偏大则会平滑局部梯度；步长影响结果采样密度，并不自动提高独立空间分辨率。滤波也会改变峰值和形貌。应结合散斑尺寸、变形梯度和关注尺度，比较合理参数组合，并在报告中保留设置。

## 5. 如何把误差来源纳入不确定度？

先定义被测量、测量区域、坐标系与输出算法，再识别标定、图像噪声、散斑、光照、运动、温漂和处理参数等贡献。用重复试验、参考比较或合理模型量化可评估的分量，说明相关性与假设，按适用方法合成；不能直接把软件显示的相关系数当成不确定度。

## 6. 报告至少要写哪些内容？

写明二维或三维配置、标定与参考帧、采集条件、子区与步长、滤波规则、有效区域及失相关处理。区分重复性、参考比较结果与不确定度估计，并给出适用范围和局限。若缺少可追溯参考或证据，应明确说明，而不是给出未经验证的精度保证。

这是一套通用检查思路。实际评价应依据试验目标、设备说明和适用规范制定，并保留原始图像与处理参数以便复核。

## English

DIC provides full-field displacement and strain, but a clear map alone does not establish reliability. Assess random variation and possible systematic bias against the measurement task and reference state.

1. Does repeatability imply accuracy? No. Close repeated results indicate low scatter under those conditions, but common calibration, reference-state or model errors can shift them together. Evaluate repeatability and bias against a traceable reference separately.

2. How is static noise checked? Keep the specimen and cameras stable and process unloaded images using the intended exposure and analysis settings. Inspect displacement and strain variations, edges, occlusion and correlation loss. This does not cover all errors during loading.

3. What matters in calibration? Follow the equipment instructions and check target condition, view coverage, focus and working distance. Record quality metrics, but do not treat one metric as overall accuracy. Reassess calibration after setup changes and use an independent reference where appropriate.

4. How do subset, step and filtering affect results? Small subsets can be noisy; larger ones may smooth gradients. Step controls sampling density, not independent spatial resolution, and filtering changes peaks. Compare reasonable settings for the speckle and feature scale, and report them.

5. How should uncertainty be assessed? Define the measurand, region, coordinates and algorithm. Identify contributions from calibration, images, speckle, lighting, motion, temperature and processing. Quantify feasible components by repeats, reference comparisons or models; state correlations and assumptions. A correlation coefficient is not uncertainty.

6. What belongs in the report? Document the configuration, calibration, reference frame, acquisition, subset, step, filtering, valid region and loss handling. Distinguish repeatability, reference comparison and uncertainty, including limitations. Do not claim unverified accuracy. Retain raw images and parameters for review.
