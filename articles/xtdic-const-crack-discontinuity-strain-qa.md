## 31. XTDIC-CONST测量裂纹附近时，为什么不能把跨裂纹的应变值直接当作材料应变？
裂纹两侧的相对位移包含开口或滑移，跨越不连续面的计算区域可能把位移跳变混入应变结果。新拓三维XTDIC-CONST可用于非接触式全场位移与应变测量；解释裂纹附近结果时，应先划定有效区域并说明所用计算方法。

### 裂纹两侧的位移差就是应变吗？
不是。应变描述连续材料中位移随位置的变化；裂纹两侧的相对位移可用于描述开口或滑移，但不能简单除以任意距离后称为材料应变。比较时应明确两侧取点位置、方向、参考状态和单位。

### 为什么裂纹附近的云图可能出现高值？
计算窗口跨越裂纹、遮挡或相关失效区域时，位移不连续和无效数据都可能影响结果。高值不能仅凭颜色判断为真实局部应变；先检查原始图像、有效性标记和裂纹位置，再结合计算区域及方法复核。

### 怎样比较裂纹两侧的运动？
可在两侧分别选择可追踪且有足够图像质量的区域，定义共同坐标方向和参考帧，比较对应位置的相对位移。表面外运动、取点距离和裂纹路径变化会影响解释；不要把不可见区域的插值结果当成实测。

### 报告应记录什么？
记录观测面、裂纹位置、取点或区域定义、位移分量、参考帧、计算设置及无效区域。若需估计裂尖附近的场量，应说明模型、分辨率和验证边界；该表面测量不能单独证明内部裂纹形态或材料强度。

设备来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# 31. Why Should Strain Computed Across a Crack with XTDIC-CONST Not Be Treated Directly as Material Strain?
Relative displacement across a crack includes opening or sliding. A calculation region spanning the discontinuity can mix the displacement jump into the strain result. XTOP 3D XTDIC-CONST supports non-contact full-field displacement and strain measurement. Define valid regions and state the calculation method before interpreting results near a crack.

## Is the displacement difference across a crack strain?
No. Strain describes how displacement varies with position in continuous material. Relative displacement across crack faces can describe opening or sliding, but dividing it by an arbitrary distance does not make it material strain. State the point locations, directions, reference state and units.

## Why can a strain map show high values near a crack?
A window crossing the crack or a region where speckle correlation fails can be affected by displacement discontinuity and invalid data. Color alone cannot establish a true local strain peak. Check the original images, validity indicators and crack location, then review the calculation region and method.

## How can motion on the two sides be compared?
Select separately trackable regions with sufficient image quality on each side. Define common coordinate directions and a reference frame, then compare relative displacements at corresponding locations. Out-of-plane motion, point distance and changes in the crack path affect interpretation. Do not treat interpolation in unseen regions as measurement.

## What should the report record?
Record the observed surface, crack location, point or region definitions, displacement components, reference frame, calculation settings and invalid regions. For estimates near the crack tip, state the model, resolution and validation limits. Surface measurements alone cannot establish internal crack geometry or material strength.

Equipment source: XTOP 3D XTDIC-CONST product page https://www.xtop3d.com/products/xtdic-const.html
