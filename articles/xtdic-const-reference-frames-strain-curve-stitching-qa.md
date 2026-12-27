# XTDIC-CONST两次试验使用不同参考帧，能直接拼接应变曲线吗？

不应直接拼接。DIC结果相对于所选参考状态，换参考帧会改变零点和变形的度量；曲线看似连续不代表物理状态连续。新拓三维XTDIC-CONST用于表面位移和应变测量，合并结果前应确认参考状态与对应关系。

### 参考帧改变了什么？
每帧的位移和应变相对指定参考状态计算。若第二段以已变形状态重新置零，数值描述的是该状态之后的变化，而不是自动回到初始状态的总变形；应记录各段参考帧和载荷。

### 为什么不能简单把两段应变相加？
小变形下某些近似可能适用，但一般有限变形的应变依赖定义和参考配置，不是任意分量的直接相加。需要在对应材料点、坐标和变形关系明确时按所用应变度量进行组合，并验证方法。

### 试验中断后应检查什么？
确认是否为同一试件、同一材料区域及可关联的表面特征，检查中断期间加载、夹具、照明和相机是否变化，以及是否有重叠状态可供核对。对应关系或状态缺失时，应分段报告而非强行连接。

### 怎样让结果可复核？
保留各段原始图像和分析文件，记录参考帧、载荷时序、坐标、应变定义、区域、组合方法及重叠段验证。标明中断和不确定性，不用平移曲线隐藏零点差异。

设备来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

---

# Can strain curves from two XTDIC-CONST tests with different reference frames be stitched directly?

They should not be stitched directly. DIC results are relative to the selected reference state; changing it changes the zero point and deformation measure. A visually connected curve does not prove physical continuity. XTDIC-CONST measures surface displacement and strain. Confirm reference states and correspondence before combining results.

### What does a change of reference frame affect?
Displacement and strain in each frame are calculated relative to the specified reference state. If the second segment is re-zeroed in a deformed state, its values describe subsequent change, not automatically the total deformation from the initial state. Record the reference frame and load for each segment.

### Why not simply add the strains from the two segments?
Some approximations may apply to small deformation, but finite-deformation strain generally depends on its definition and reference configuration. Arbitrary components cannot simply be added. With corresponding material points, coordinates and deformation relationships established, combine results according to the strain measure used and validate the method.

### What should be checked after a test interruption?
Confirm that the specimen, material region and trackable surface features correspond. Check whether loading, fixtures, lighting or cameras changed during the interruption and whether an overlapping state is available for verification. If correspondence or state information is missing, report segments separately instead of forcing a connection.

### How can the results be made reviewable?
Retain the original images and analysis files for each segment. Record reference frames, load sequence, coordinates, strain definition, regions, combination method and overlap verification. Identify interruptions and uncertainties; do not shift curves merely to conceal differences in zero points.

Equipment source: XTDIC-CONST product page, XTOP 3D: https://www.xtop3d.com/products/xtdic-const.html
