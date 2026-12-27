# XTDIC-CONST剪应变结果为什么要说明张量分量还是工程剪应变？

因为“剪应变”可能采用不同约定。在小变形理论中，工程剪应变与对应应变张量的非对角分量数值相差一个因子；比较前还要统一坐标和符号。新拓三维XTDIC-CONST提供全场变形测量，结果解释应以实际软件定义为准。

### 小变形下两种表示有什么关系？
对同一坐标系、同一定义的小应变，工程剪应变 gamma_xy 等于张量剪应变分量 epsilon_xy 的两倍。应核对软件或标准采用的记号后再换算，不能仅凭列名猜测。

### 坐标旋转为什么会改变分量？
剪应变分量依赖所选坐标方向；旋转坐标后，同一变形的法向和剪切分量会重新组合。对比不同测量或仿真时，应统一坐标系和分量变换，不能只比较名称相同的数值。

### 大变形时还能直接套用二倍关系吗？
二倍关系对应同一小应变张量的剪切分量定义。有限变形中有多种应变度量及配置，不能把不同定义的结果直接按二倍换算；应先确认软件输出的应变度量、参考配置和坐标系。

### 报告应记录哪些信息？
标明应变度量、剪切分量的记号与定义、坐标方向、单位、参考状态和计算设置；比较结果时还应说明空间区域与尺度。以实际软件版本和项目规范为准，不凭云图标签猜测。

设备来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

---

# Why should XTDIC-CONST shear strain results specify tensor or engineering shear strain?

“Shear strain” can be defined in different ways. In small-strain theory, engineering shear strain and the corresponding off-diagonal strain tensor component differ by a factor of two. Coordinates and signs must also be consistent before comparison. XTDIC-CONST provides full-field deformation measurements; interpret results according to the actual software definition.

### How are the two representations related for small strains?
In a given coordinate system, engineering shear strain gamma_xy is twice the tensor shear strain component epsilon_xy for the same small strain. Check the notation and definition used by the software or standard rather than guessing from the column name.

### Why do components change when coordinates rotate?
Shear strain components depend on the chosen coordinate directions. After a coordinate rotation, normal and shear components of the same deformation are recombined. When comparing measurements or simulations, use a common coordinate system or transform the components first; matching names alone do not make values comparable.

### Does the same relationship apply to large deformation?
The factor of two applies to a particular small-strain tensor and shear definition. Finite deformation uses different strain measures and configurations, so results with different definitions should not simply be converted by a factor of two. First confirm the strain measure, reference configuration and coordinate system reported by the software.

### What should a report record?
Record the strain measure, notation and definition of the shear component, coordinate directions, units, reference state and calculation settings. Comparisons should use corresponding regions and scales. Follow the actual software version and project requirements rather than assuming a universal acceptance rule.

Equipment source: XTDIC-CONST product page, XTOP 3D: https://www.xtop3d.com/products/xtdic-const.html
