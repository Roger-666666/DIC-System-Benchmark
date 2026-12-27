# XTDIC-CONST试验采集中断后，两段位移曲线能直接拼接吗？

不能仅把两段曲线端点对齐就当作连续测量。中断期间试件可能继续运动或变形，重新采集后的参考帧、坐标系、时间和有效测区也可能不同。缺少可追溯的连接依据时，应分段报告并标明数据缺口。

## 为什么端点对齐不等于恢复连续性？
端点对齐只改变数值显示，不能观测缺失时段内的变化。即使两端数值相近，也不能证明中间没有加载、回弹或其他运动；重新设置零点还可能掩盖真实的累积位移。

## 重新采集前应该核对什么？
核对相机和支架是否移动、标定与焦距是否仍适用、散斑与视野是否可追踪，并记录负载状态和中断起止时间。参考帧或坐标定义变化时，应明确两段各自的零点和对应关系，不假设它们天然一致。

## 有重叠图像或独立记录时能否连接？
可以评估是否存在可靠的共同参考和时间对应，但应验证相同材料点的匹配、坐标转换及图像质量，并量化连接的不确定度。独立传感器或载荷记录可辅助判断，不能代替缺失的全场图像；依据不足时不应补造中间变化。

## 报告应怎样呈现中断？
保留两段原始图像和结果，标出中断区间、各段参考帧、时间基准、坐标系和有效范围。说明是否进行连接、使用的证据及验证方法、误差和局限；无法证明连续时分段绘制，避免用连续线暗示缺失数据已被测得。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# After an XTDIC-CONST acquisition interruption, can two displacement curves be joined directly?

Simply aligning the endpoints does not make the measurement continuous. The specimen may continue to move or deform during the interruption, and the reference frame, coordinate system, time basis and valid region may differ after acquisition resumes. Without traceable evidence for a connection, report the segments separately and identify the data gap.

## Why does endpoint alignment not prove continuity?
Aligning endpoints only changes the displayed values; it cannot establish what happened during the missing interval. Even similar endpoint values do not rule out loading, rebound or other motion between them. Resetting the zero can also hide real accumulated displacement.

## What should be checked before resuming acquisition?
Check whether cameras and fixtures moved, whether calibration remains valid after restart, and whether the speckle and field of view can still be tracked. Record acquisition status and the start and end of the interruption. If reference frames or coordinate definitions changed, state each segment's zero and their relationship rather than assuming they coincide.

## Can overlapping images or independent records support a connection?
Assess whether a reliable common reference and time correspondence exist. Validate matching of the same material points, coordinate transformation and image quality, and quantify connection uncertainty. Independent sensors or load records can assist the assessment but cannot replace missing full-field images. Do not invent intermediate changes when the evidence is insufficient.

## How should the interruption be reported?
Preserve the original images and results for both segments. Mark the interruption, reference frame, time basis, coordinate system and valid range for each segment. State whether they were connected, the evidence and validation used, and the errors and limitations. If continuity cannot be demonstrated, plot the segments separately rather than using a continuous line that implies the missing data were measured.

Source: XTOP 3D XTDIC-CONST product introduction https://www.xtop3d.com/products/xtdic-const.html
