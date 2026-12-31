# DIC照明会让试件升温吗？用对照试验区分热变形与测量漂移

做长时间、小应变DIC试验时，灯打开后云图缓慢变化，并不一定是试件在受载，也不一定是软件“漂移”。照明能量可能使试件、夹具或附近结构升温；相机支架和镜头也可能随温度变化。另一方面，亮度、反光或散斑变化会影响相关计算。**先测温、做对照，再判断来源**，比直接把趋势清零更可靠。

## 先分清三类变化

1. **真实热变形**：照明使试件温度或温度分布改变，材料膨胀、约束或温差弯曲会产生真实位移和应变。DIC看到它并不意味着DIC错了；但它可能不是原本希望测量的载荷响应。
2. **测量系统或支撑变化**：灯加热夹具、相机支架或镜头，试件与相机的相对位置、成像或标定状态可能改变。刚体位移不等于应变，局部趋势也不能仅凭一张云图归因。
3. **图像与相关问题**：照明方向、强度或反射改变可改变灰度与局部对比度；饱和、阴影、散斑涂层变化或失焦也可能带来假信号。先看原始图、相关质量和有效点分布，不要只看结果曲线。

哪类占主导取决于光源、距离、照射时间、材料、表面、环境与约束。LED也不是“绝对不加热”；不能只按灯的名称判断，应在实际布置下验证。

## 一个量级示例，不是修正公式

若均匀、自由膨胀的材料线膨胀系数假设为12×10⁻⁶/℃，均匀升温1℃，一维热应变的估算量级约为12微应变。这只是说明小温变可能与小应变测量同量级，不代表某台设备的误差。温度梯度、夹持约束、材料方向性及参考时刻都会改变实际结果；不能拿这个数直接从云图中扣除。

## 在实际布置下做成对空载试验

保留正式试验的试件、散斑、夹具、相机位置、视野和环境。先定义关心的位移/应变区域、持续时间以及允许影响，再记录光源类型、功率设置、距离、角度和开灯时刻。不要为得到好看的静态曲线而改变正式工况后仍声称已验证原工况。

- **工况A**：采用正式照明，从约定的初始热状态开始，空载连续采集到覆盖正式测量时长，并记录稳定段。
- **工况B**：其他条件尽量一致时降低照明热输入，例如换用经过验证的低热输入照明或改变照射方式；仍需保证相机能看到可用散斑。全黑时无法进行正常DIC相关，不应把“关灯无图”当作有效对照。
- 让试件和支撑回到可比初始状态，重复并尽可能交替顺序，记录温度和时间，而不是只比较一次先A后B。必要时在不改变试件热状态的前提下做独立成像稳定性检查。切换光源也可能改变亮度与反光，因此对照差异不自动等于热效应。

相机曝光、增益等设置应记录并尽量固定；若必须改变以避免过曝，要说明这项变化并检查相关质量。保持足够对比度且避免饱和。确认测温探头、线缆和灯座不会碰动试件、遮挡关键散斑或额外改变散热；风扇气流也可能改变结果。

## 用独立证据交叉判断

在不影响测量的位置，测量试件代表性区域、夹具及环境的温度并与图像时间对齐。单点温度不能证明整个表面均匀；若可能存在梯度，应增加测点。红外测温需考虑发射率、反射和视角，接触探头需考虑接触及响应时间。用合适的独立位移/应变测量或已知稳定参考，检查DIC趋势；参考物自身也要检查热稳定性。

对照每个时段的温度、原始图、相关有效率、位移与应变曲线：温度和独立测量共同支持的变化，更可能含真实热响应；仅成像质量变坏时应先排查图像；稳定参考与试件同时表现出共同趋势时，还需检查相机、支撑和环境。相关性不是因果证明，必要时单独改变一个因素并重复。

## 如何使用结果

比较成对试验中所需区域和时长内的差异、重复性及不确定度，按项目允许影响判断是否可接受。若不可接受，可评估增大距离、降低热输入、遮热或预热至相对稳定，但每次改变后要重新检查图像质量、温度场和测量结果。预热只可能减小瞬态，不保证温度均匀或消除漂移。若照明本身改变试件工况，应在报告中说明，而不是无条件相减。

报告保存光源与相机设置、初始和随时间变化的温度、参考帧、ROI、相关参数、对照顺序、独立核验方式、重复结果以及适用时长。最终结论应是“在这些条件和该时间窗口内，影响是否满足本项目要求”，而不是对所有试件和设备作普遍保证。

# Can DIC lighting warm the specimen? Separating thermal deformation from measurement drift

In long, small-strain tests, a slow DIC trend after a lamp is switched on is not automatically a loaded response or a software error. Illumination may warm the specimen, fixture or nearby structures; the camera support and lens may also change with temperature. Brightness, reflection and speckle changes can instead affect correlation. Measure temperature and run controls before zeroing a trend.

## Distinguish three effects

First, the specimen and fixtures can genuinely deform as temperature or temperature gradients change. DIC measures what the surface does; that does not automatically mean the change came from mechanical loading. Second, camera support, lens or relative positions may change, producing apparent motion. A rigid displacement is not strain, and neither should be identified from a single contour alone. Third, changing highlights, shadows, exposure or speckle contrast can affect correlation. Review original images, correlation quality and residuals as well as the result.

Lamp type alone does not determine heating. Power, distance, exposure time, material, surface and surroundings matter. An LED is not automatically heat-free.

## An order-of-magnitude example, not a correction

For a freely expanding material with a coefficient of 12 × 10⁻⁶/°C, a uniform rise of 1°C corresponds to about 12 microstrain. This illustrates why a small temperature change can matter in a small-strain test; it is not an uncertainty specification or a correction. Gradients, constraints, time history and material behavior can change the response. Do not subtract this number from a result.

## Paired unloaded controls in the actual setup

Install the specimen, fixture, cameras and lighting as for the test. Define the regions, displacement or strain components, duration and acceptance criteria in advance. Record lamp power, distance, angle, on/off times, camera settings and the environment. Compare an unloaded sequence with the intended lamp operation against a control with illumination off or reduced while retaining adequate image quality. Where practical, repeat and alternate the order, starting from comparable thermal states. Keep exposure, focus and processing settings fixed when comparing runs; record unavoidable changes.

Measure temperature independently at relevant locations on the specimen, fixture and camera support, without disturbing the measurement. Synchronize those readings with images. Compare time histories, spatial patterns and correlation quality rather than only the final value. A stable independent reference or known rigid-body control can help separate system motion from specimen deformation, but must itself be checked for thermal stability.

## Interpret and report with limits

A repeatable trend correlated with lamp operation and temperature supports a thermal contribution, but does not by itself identify every cause. A trend also present in the control suggests other drift; altered image quality requires separate investigation. Avoid zeroing or subtracting a slow trend as a generic fix. If the effect is significant against the required tolerance, adjust the setup, allow stabilization or reduce heating, then repeat the control under actual test conditions. Record raw data, settings, temperatures, timing, comparison and remaining uncertainty. The validated range belongs to this particular setup and duration, not all DIC systems.
