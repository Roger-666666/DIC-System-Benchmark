# DIC测量前怎么判断图像是否可靠？ / Checking Image Reliability Before DIC

[中文](#zh) | [English](#en)

<a id="zh"></a>
## 中文

数字图像相关（DIC）通过比较加载前后的表面图像估计位移，再由位移场计算应变。云图看起来连续，并不自动意味着结果可靠。以下是通用测量流程，不对应真实客户、项目或测试结果。

## 1. 为什么图像质量要在加载前检查？
相关计算需要在变形前后识别同一局部纹理。失焦、反光饱和、运动模糊或遮挡会减少可匹配的信息。先检查目标区域是否完整、清晰、曝光适当，并在整个加载范围内保持可见；双相机测量还要检查两侧共同视野和标定状态。

## 2. 散斑只要黑白分明就够了吗？
不够。纹理应有足够对比度和随机性，避免大面积纯色、重复图案与粘连斑块；斑点在图像中的大小也要适合相机成像和软件设置。先拍试图，在实际视场内检查纹理，而不是只凭肉眼看试件。涂层还应与材料和加载条件相容，不应在试验中脱落或明显改变试件响应。

## 3. 静态图像能说明什么？
固定试件和测量系统，在不加载时采集参考图及一组图像，使用计划中的参数处理。观察表观位移、应变的波动、空间分布和无效区域，可为本次条件下的噪声评估提供线索。它不是系统准确度的完整证明，也不能替代标定与独立验证。

## 4. 子区和步长怎么选？
较大的子区通常包含更多纹理，有助于匹配稳定，但可能平均掉局部变化；较小子区能保留更多局部信息，却可能对噪声和纹理不足更敏感。步长影响输出点间距，但点更密不等于独立空间分辨率更高。应结合图像质量、预期梯度和软件说明，用试验数据比较并记录设置。

## 5. 云图出现斑块或异常尖峰怎么办？
先查看原始图像、相关质量指标及无效点，排查曝光变化、遮挡、模糊、纹理损坏和超出跟踪范围的运动。不要仅靠平滑或反复调整色标把异常“消掉”。改善采集条件后复测，并对边界、遮挡附近及高梯度区域格外谨慎。

## 6. 如何复核结果？
在适用条件下，可用已知位移或独立测量方法核对关键区域，并比较重复试验。记录标定、视场、曝光、参考帧、处理参数和加载同步方式；明确测量范围、噪声及不确定度评估条件。验证结果只适用于相应配置和条件，最终判断仍需结合试验规范。

可靠的DIC结果来自图像、标定、参数与复核的共同约束，而不是单凭一张漂亮云图。

---

<a id="en"></a>
## English

Digital image correlation (DIC) compares surface images before and during loading to estimate displacement and derive strain. A continuous-looking map is not, by itself, proof of reliable data. This is a generic workflow, not a real customer, project or test result.

### 1. Why check images before loading?
Correlation must identify the same local texture across images. Defocus, saturated reflections, motion blur and occlusion reduce usable information. Check that the region of interest is complete, sharp and properly exposed and remains visible through the intended motion. For stereo measurement, check the common field of view and calibration as well.

### 2. Is black-and-white contrast enough for a speckle pattern?
No. Texture should have sufficient contrast and randomness, without large uniform areas, repetitive patterns or merged spots. Its apparent size must suit the imaging setup and processing settings. Inspect trial images in the actual field of view, not just the specimen by eye. The coating must also remain compatible with the material and loading conditions, without peeling or significantly changing the response.

### 3. What does a static image sequence tell us?
With the specimen and measurement system fixed and unloaded, acquire a reference and a sequence of images, then process them with the planned settings. Apparent displacement and strain fluctuations, their spatial distribution and invalid regions provide clues to noise under those conditions. This is not a complete proof of accuracy and does not replace calibration or independent validation.

### 4. How should subset size and step be chosen?
A larger subset usually contains more texture and can improve matching stability, but may average local changes. A smaller subset may retain more local detail while being more sensitive to noise and insufficient texture. Step affects output point spacing; denser points do not necessarily mean better independent spatial resolution. Compare settings against image quality, expected gradients and software guidance, and record the choice.

### 5. What if the map shows patches or spikes?
Inspect the raw images, correlation-quality indicators and invalid points first. Check for exposure changes, occlusion, blur, damaged texture and motion beyond the tracking range. Do not simply smooth the map or change its colour scale to hide anomalies. Improve acquisition and repeat the test, taking particular care near boundaries, occlusions and strong gradients.

### 6. How can results be checked?
Where applicable, compare key regions with a known displacement or an independent measurement method and examine repeat tests. Record calibration, field of view, exposure, reference frame, processing settings and loading synchronization. State the conditions used to assess range, noise and uncertainty. Validation applies to the configuration and conditions tested; final judgement must also follow the test specification.

Reliable DIC results depend on images, calibration, processing choices and checks together—not on an attractive map alone.
