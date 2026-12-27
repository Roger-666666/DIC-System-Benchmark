# XTDIC-CONST重复试验时，图像中的同一矩形就是同一材料区域吗？

不一定。像素位置属于相机图像，不天然等同于试件上固定的材料位置。重新装夹、相机姿态或视野改变，乃至试件变形，都可能使相同矩形覆盖不同区域。跨试验比较应先定义物理位置并核实对应关系。

## 为什么固定像素框可能改变物理位置？
像素框固定在图像坐标中；试件平移、转动、离面运动或相机位置变化时，框内的表面点及所覆盖的实际尺寸可能变化。观察坐标相同并不证明材料点相同。

## 怎样确定可比较的区域？
在试验前依据试件几何、标记或约定的基准定义区域和方向；各次采集后检查重建、标定和区域覆盖，使用适当的配准或材料点追踪方法建立对应关系。不同试件只能比较相应物理位置，不能声称追踪了同一份材料。

## 区域平均值接近就说明结果一致吗？
不能只看平均值。不同区域的范围、有效点比例和应变梯度可能不同，平均会掩盖局部差异。应比较相应区域的有效覆盖、分布和处理尺度，同时考虑定位与测量不确定度。

## 报告需要保留哪些定位信息？
记录试件标识、区域相对几何基准的位置与尺寸、坐标和方向、参考帧、配准方法与误差、有效范围及处理参数。附原始图像或区域示意，便于复核；对应关系无法验证时应限制比较结论。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# In repeated XTDIC-CONST tests, does the same image rectangle cover the same material region?

Not necessarily. Pixel positions belong to the camera image and do not inherently identify fixed material positions on the specimen. Re-mounting the specimen, changes in camera pose or field of view, and specimen deformation can make the same rectangle cover different regions. Define physical locations and verify correspondence before comparing tests.

## Why can a fixed pixel box cover a different physical location?
The box is fixed in image coordinates. Specimen translation, rotation or out-of-plane motion, or a change in camera position, can change the surface points and physical dimensions covered by the box. Identical image coordinates do not prove that the material points are the same.

## How can comparable regions be defined?
Before testing, define the region and orientation using specimen geometry, markers or an agreed reference. After each acquisition, check overlap, calibration and coverage, and use suitable registration or material-point tracking to establish correspondence. Across different specimens, only corresponding physical locations can be compared; they are not the same piece of material.

## Do similar region averages mean the results agree?
Not by themselves. Regions may differ in extent, valid-point fraction and strain gradients, and an average can hide local differences. Compare valid coverage, distributions and processing scales in corresponding regions, while considering localization and measurement uncertainty.

## What location information should the report retain?
Record specimen identity, region position and dimensions relative to geometric references, coordinates and orientation, reference frames, registration method and error, valid coverage and processing parameters. Include original images or region diagrams for review. Limit comparison conclusions when correspondence cannot be validated.

Source: XTOP 3D XTDIC-CONST product introduction https://www.xtop3d.com/products/xtdic-const.html
