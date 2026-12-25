# DIC散斑质量采集前检查 / DIC Speckle Quality Preflight

[中文](#中文) | [English](#english-dic-speckle-quality-preflight-checklist)

## 中文

DIC依靠图像中可识别的灰度纹理追踪位移和应变。散斑看起来“黑白分明”并不意味着一定适合计算：成像、表面、加载和算法设置共同影响结果。正式采集前，可以用下面的清单逐项检查。

## 1. 覆盖与附着

检查感兴趣区域是否连续覆盖，边缘、孔附近和预计大变形区有没有空白。散斑与基底应牢固贴合；若加载中脱落、开裂或滑移，算法追踪的可能是涂层而不是试样。先做与实际工况相近的预试，观察纹理是否保持。

**2. 对比度与曝光。** 查看原始灰度图和直方图：亮部过曝或暗部压死会丢失纹理。调整照明与曝光，避免高光和阴影随加载变化；不要只凭增强后的显示图判断原始数据质量。

**3. 尺度与分布。** 在实际视场和分辨率下检查，而不是只看肉眼效果。每个相关子区应有足够且有辨识度的灰度变化；斑点太细可能被模糊吞掉，太大或重复排列则可能降低区分度。结合镜头、子区大小和软件提示试算，不套用未经验证的固定尺寸。

**4. 焦点与运动模糊。** 放大检查整个测量区的图像，确认纹理边缘清晰；三维系统还要分别检查两台相机。动态采集时按运动速度检查曝光时间是否引入模糊，同时保证光照充足。不要通过后处理锐化代替重新采集。

**5. 视野与遮挡。** 确认加载全过程中感兴趣区留在视野内；夹具、反光、离面运动或表面遮挡都可能造成局部失相关。三维测量还需检查左右图共同可见区域和标定有效范围。

**6. 试算与复核。** 用静止图像和可控位移做预试，查看相关质量、失效区域及位移噪声；条件允许时与独立参考比较。改变子区和步长检查结果敏感性，但不要靠调参掩盖差图。记录图像、光照、参数和失效位置，便于复现。

这份清单用于前期排查，不是通用合格阈值。散斑质量、标定、同步与误差评估应结合试验目的共同验证；发现问题时，优先检查原始图像并补采。

---

## English: DIC Speckle Quality Preflight Checklist

DIC tracks displacement and strain using identifiable image texture. A visually high-contrast pattern is not automatically suitable: imaging, surface behavior, loading and analysis settings all matter.

**1. Coverage and adhesion.** Check the entire region of interest, including edges, holes and areas of large deformation. A coating that flakes, cracks or slips may track differently from the specimen. Run a representative pretest and watch whether the pattern remains attached.

**2. Contrast and exposure.** Inspect raw grayscale images and histograms. Clipped highlights and shadows lose texture. Adjust illumination and exposure to avoid changing glare or shadows during loading; do not judge only an enhanced display.

**3. Scale and distribution.** Inspect at the actual field of view and resolution. Each correlation subset needs distinctive grayscale variation. Features that are too fine may blur away, while large or repetitive patterns may be ambiguous. Trial the camera and subset settings instead of applying an unvalidated fixed size.

**4. Focus and motion.** Check focus at the test plane for each camera. In dynamic measurements, motion during exposure can smear the texture; balance exposure time, illumination and signal quality. Do not rely on post-processing to recover detail that was never captured.

**5. Coverage and visibility.** Verify the region stays visible throughout the expected motion and deformation. Avoid occlusion at edges and holes. For stereo DIC, both cameras need a clear common view, and calibration and focus should be checked before acquisition.

**6. Trial and record.** Run a short representative trial and inspect correlation quality, displacement continuity and whether the surface pattern survives loading. Record images, lighting, exposure and analysis settings to make the result reproducible. If tracking is poor, improve imaging or the pattern first rather than smoothing away the warning.
