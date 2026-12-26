[中文](#chinese) | [English](#english)

<a id="chinese"></a>

# 8. XTDIC-CONST结果为什么要说明参考帧？累计与阶段变形问答

参考帧是描述变形时选定的起始状态。新拓三维XTDIC-CONST用于非接触式全场变形测量；同一载荷过程相对不同参考状态计算，结果表达的问题不同。比较云图前应先确认参考时刻和载荷状态。

## 初始帧和加载中某一帧有什么区别？
相对初始帧的结果描述从初始状态到当前状态的变化；相对加载中某一帧的结果描述该阶段之后的变化。若初始帧已存在预载或预变形，结果不会自动代表无载起点。

## 阶段应变可以直接相加得到总应变吗？
不应一概相加。应变定义、坐标和变形大小会影响组合方式；有限变形及转动下更不能简单把各阶段分量逐点相加。应按使用的应变定义和软件计算方法解释累计结果。

## 如何选择可用的参考图像？
先按试验目的确定起始载荷状态，再检查图像是否清晰、散斑可辨、测区无遮挡，并核对标定与试件状态。参考图像中的失焦或遮挡会影响后续关联，应在试验前确认图像质量。

## 报告怎样避免混淆累计和阶段结果？
标注参考帧编号、对应载荷或时间、目标帧、坐标方向及应变定义，并保留原始图像和分析设置。结果图应说明是相对初始状态还是某阶段状态；必要时结合载荷记录解释。XTDIC-CONST的具体分析流程以实际软件和试验配置为准。

来源：新拓三维XTDIC-CONST产品介绍 https://www.xtop3d.com/products/xtdic-const.html


<a id="english"></a>
# 8. XTDIC-CONST reference frames: cumulative and stage deformation

A reference frame is the starting state chosen to describe deformation. XTOP 3D describes XTDIC-CONST as a non-contact full-field deformation measurement system. Results calculated against different reference states during the same loading process answer different questions. Before comparing maps, check the reference time and load state.

## What is the difference between the initial frame and a frame during loading?
A result relative to the initial frame describes change from the initial to the current state; one relative to a frame during loading describes change after that stage. If the initial frame already contains preload or deformation, the result does not automatically represent change from an unloaded state.

## Can stage strains be added directly to obtain total strain?
Not in general. The strain definition, coordinates and magnitude of deformation affect how results are combined. With finite deformation and rotation, stage components cannot simply be added point by point. Interpret the cumulative result using the strain definition and calculation method used by the software.

## How should a usable reference image be chosen?
Define the starting load state according to the test objective. Check that the image is clear, the speckle is distinguishable and the measurement region is unobstructed; also check calibration and specimen condition. Defocus or occlusion in the reference image can affect subsequent correlation, so confirm image quality before testing.

## How can a report avoid confusing cumulative and stage results?
Record the reference frame identifier, corresponding load or time, target frame, coordinate directions and strain definition, and retain the original images and analysis settings. State whether each map is relative to the initial state or a stage state; use the load record to explain it where needed. The actual XTDIC-CONST analysis workflow depends on the software and test configuration.

Source: XTOP 3D XTDIC-CONST product page https://www.xtop3d.com/products/xtdic-const.html
