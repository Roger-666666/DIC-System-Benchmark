# 全场位移云图为什么不能直接当作变形？XTDIC测量中的刚体运动

[中文](#中文) | [English](#english-displacement-and-rigid-body-motion-in-xtdic-measurements)

## 中文

新拓三维XTDIC-CONST提供非接触式全场位移与应变测量。试件在载荷下可能同时移动、转动和变形，理解这些分量有助于正确解释云图。以下是通用分析思路，不对应真实项目或结果。

## 位移为什么不等于变形？
位移是某点相对参考状态的位置变化；变形则关注材料点之间的相对运动。整个试件平移时，每个点都可能有非零位移，但理想刚体平移不产生应变。转动也会使各点位移不同，因此不能只看位移幅值判断变形大小。

## 什么是刚体运动？
刚体运动包括整体平移和转动，理想情况下点间距离不变。实际试验中它可能来自夹具间隙、支撑运动或试件整体转动，与材料自身变形叠加。坐标方向和参考帧选择也会影响位移分量的解读。

## 如何读位移与应变云图？
先确认参考帧、坐标系、单位和视野，再结合边界条件观察位移。关注相邻区域的相对位移和应变分布，检查遮挡、散斑或失相关。应变涉及位移空间变化，局部异常还需结合数据质量、计算尺度和重复测量判断。

## 应该去除刚体运动吗？
取决于问题。研究局部变形时，可依据试验目的选取参考区域或坐标变换，区分整体运动与变形；整体运动本身也是目标时则不应随意消除。记录处理方法，避免参考选择引入的差异被误认为物理结果。

## XTDIC-CONST适合用于什么？
新拓三维XTDIC-CONST面向非接触式全场应变与变形测量，官网介绍其支持平面二维和曲面三维测量，可用于静态和动态载荷。选型仍需结合视野、运动方向、采集条件与所需结果，确认具体配置。

来源：新拓三维XTDIC-CONST产品介绍 https://www.xtop3d.com/products/xtdic-const.html


## English: Displacement and rigid-body motion in XTDIC measurements

XTDIC-CONST is XTOP 3D's non-contact full-field strain measurement system. A specimen may translate, rotate and deform under load. Distinguishing these components helps interpret a displacement map. This is a general guide, not a customer case or test result.

## Why is displacement not the same as deformation?
Displacement is a point's change in position relative to a reference state. Deformation concerns relative motion between material points. Ideal rigid translation can produce large displacement without strain. Rotation produces different displacement at different points, so magnitude alone does not establish deformation.

## What is rigid-body motion?
Rigid-body motion includes translation and rotation without changing distances between points in the ideal case. Fixture clearance, support movement or specimen rotation may be superimposed on deformation. Coordinate direction and reference frame affect interpretation.

## How should displacement and strain maps be read?
First check the reference frame, axes, units and field of view, then interpret displacement with the boundary conditions. Compare relative displacement and strain in adjacent regions; check occlusion, speckles and correlation failures. Assess local anomalies using data quality, calculation scale and repeat measurements.

## Should rigid-body motion be removed?
It depends on the question. For local deformation, an appropriate reference region or coordinate transformation can help distinguish overall motion from deformation. If overall motion is the target, do not remove it indiscriminately. Record the method and reference choice so that introduced differences are not mistaken for physical results.

## What is XTDIC-CONST suited to?
XTDIC-CONST is intended for non-contact full-field strain and deformation measurement. Its product page describes planar 2D and curved-surface 3D measurement under static and dynamic loads. Confirm the configuration against the field of view, motion direction, acquisition conditions and required results.

Source: XTOP 3D XTDIC-CONST product page, https://www.xtop3d.com/products/xtdic-const.html
