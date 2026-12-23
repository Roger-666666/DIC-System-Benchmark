# 一个姿态采多帧：定点批量采样怎么滤掉微气流扰动

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 风洞里的模型停着也会被气流吹得发飘，单帧读数忽高忽低。定点批量采样就是每到一个姿态连采多帧、取平均、看离散度，把随机扰动压下去。它什么时候合适、什么时候反而有害，这篇讲清楚。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [姿态逐级调节的采样难题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [定点批量采样的节拍](#chinese-section-4)
- [微气流扰动从哪来](#chinese-section-5)
- [多帧怎么滤掉随机误差](#chinese-section-6)
- [重复性与可信度怎么看](#chinese-section-7)
- [稳态与动态的取舍](#chinese-section-8)
- [采样参数与工况匹配](#chinese-section-9)
- [采样做偏的几种症状](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

固定翼姿态试验是一档一档调的，模型每转到一个新角度，风洞里还留着微气流和轻微抖动。单张照片把瞬时抖动也拍了进去，算出的姿态角忽高忽低，很难说清是模型真在动，还是气流在捣乱。源文的做法是定点批量采样：模型每调一个姿态角，系统自动连采多帧高清序列图像，把这一档的稳态数据采完再进下一档，用多帧平均压掉气流微扰动、模型轻抖和环境光影噪声。要点在于分清工况：稳态姿态适合多帧平均，连续扫描和快速机动这么干会把真实变化抹平；若试验本身准静态、单点读数也够，批量采样只是锦上添花，不必配复杂。

<a id="chinese-section-2"></a>

## 姿态逐级调节的采样难题

| 姿态调节特点 | 采样难点 |
|---|---|
| 角度步距小、档位密 | 每档停留时间短 |
| 到位后需短暂稳定 | 前几帧仍在晃动 |
| 风洞气流持续微扰 | 单帧含随机噪声 |
| 攻角、侧滑角逐级切换 | 各档数据要可比 |

固定翼模型姿态调节频次高、角度步距小，这是源文的原话。档位一密，每档能停留的时间就被压缩；模型从上一档转到下一档，执行机构和气流都要几帧才缓过来；再加上风洞里始终有微气流扰动和轻微抖动，单帧图像里既有姿态信息，也有随机噪声。若每档只拍一张，噪声会被当成模型运动，前后档之间也对不齐。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 拿到什么 |
|---|---|---|
| 稳态姿态数据 | 姿态到位后连采多帧 | 单档可平均 |
| 过滤随机误差 | 多帧统计处理 | 重复性提高 |
| 看清微小形变 | 高帧频、短曝光 | 帧间差异可信 |
| 多姿态连续作业 | 自动批量采集 | 档位节拍一致 |
| 姿态时序一致 | 双测头同步触发 | 两路同一时刻 |
| 风洞杂光光影 | 脉冲触发频闪 | 帧间亮度稳定 |

要采多帧，先得每帧都站得住。高帧频和短曝光把姿态微调、微风扰偏移冻在单帧里，帧与帧之间的差异才主要来自气流和抖动，而不是运动模糊；脉冲触发频闪让每帧的照明条件接近，避免把光影起伏算成模型位移；双测头同步触发让同一帧里两路图像对得上。采样节拍、曝光和触发是一套东西，只调其中一样，多帧平均的效果会打折。

<a id="chinese-section-4"></a>

## 定点批量采样的节拍

| 阶段 | 系统动作 | 判断 |
|---|---|---|
| 姿态到位 | 等待模型稳定 | 确认档位锁定 |
| 连续采集 | 自动拍多帧序列 | 帧数足够 |
| 稳态核对 | 看帧间离散度 | 无明显异常抖动 |
| 换档 | 清空缓存再采集 | 两档不混 |

定点批量采样听上去简单，节拍要卡准。模型转到目标角度并锁定后，最好先等几帧让机构和气流缓过来，再让系统连采一段高清序列；采完先看帧间离散度，明显偏大的帧要剔除，确认这一档稳定了再进下一档。换档时采集缓存要清干净，别把上一档尾帧混进下一档平均。源文把这套机制用在固定翼姿态试验上，原因就是它的姿态逐档调节、每档可以停稳。

<a id="chinese-section-5"></a>

## 微气流扰动从哪来

风洞不是静水池。风扇、导流片、洞壁边界层和模型自身尾流都会带来小尺度湍流，模型即使锁在某个角度，气动力也会有细小脉动；模型支架、执行机构还会带来轻微抖动。这些扰动作用在图像上，就是标记点位置的逐帧漂移，以及翼面局部明暗的起伏。单帧里分不清哪部分是真实姿态、哪部分是扰动；多帧连采后，随机扰动在平均中相互抵消，系统性变化才会留下来。这就是多帧平均能提升单姿态数据稳定性的道理。

<a id="chinese-section-6"></a>

## 多帧怎么滤掉随机误差

| 扰动来源 | 画面表现 | 多帧处理 |
|---|---|---|
| 微气流 | 标记点小幅漂移 | 平均后收敛 |
| 模型轻抖 | 帧间姿态角跳动 | 看离散度判别 |
| 环境光影 | 局部亮度起伏 | 多帧平滑 |
| 随机噪声 | 像素级抖动 | 统计抑制 |

多帧的用法分两层。第一层是平均：对同一姿态下的多帧解算结果取平均，随机方向的漂移互相抵消，姿态角和标记点坐标会向真值收敛。第二层是统计判断：看多帧结果的离散度，离散小说明这一档采得稳，离散大说明气流扰动强或模型没停住，需要加采或检查支撑。要注意，平均只能压随机误差，压不掉系统误差；相机支架动了、基准偏了、标定错了，采再多帧也还是偏的。

<a id="chinese-section-7"></a>

## 重复性与可信度怎么看

重复性和可信度不是一回事。重复性好，指同一姿态反复采几次，结果彼此接近；可信度高，还要看这个接近的值是不是真的。多帧平均主要改善前者：单帧噪声大时，一档采几帧，均值就稳了，下一次吹风再采同一角度还能对上。后者要靠标定、坐标转换和同步触发兜底，靠多采帧补不回来。实际试验里可以这样看：同档多帧离散度小、换档后回采同一角度结果一致、两路测头各自解出的姿态差在允许范围内，三条都过，单姿态数据才算拿得出手。

<a id="chinese-section-8"></a>

## 稳态与动态的取舍

| 工况 | 采样方式 | 理由 |
|---|---|---|
| 稳态姿态 | 定点多帧平均 | 压随机扰动 |
| 连续扫描 | 连续采集、逐帧解算 | 不抹平真实变化 |
| 快速机动 | 高帧频时序跟踪 | 捕捉瞬态 |
| 颤振类试验 | 连续时序、模态分析 | 保留频率成分 |

多帧平均不是越用越好。稳态试验里模型在每个角度停得住，平均有收益；姿态连续扫描或快速机动时，模型本来就在动，把多帧一平均，等于给真实运动做了低通滤波，姿态角曲线会被抹平，峰值也抓不住。这类工况要改成连续采集、逐帧解算、按时序跟踪；做颤振和模态试验时更要保住时序和频率成分，不能为了数据平滑牺牲动态信息。源文把批量采样定位为风洞稳态试验的常规工艺，这个前提要记牢。

<a id="chinese-section-9"></a>

## 采样参数与工况匹配

参数要跟着工况走。稳态档位停留时间长，可以多采几帧，关心的是帧间一致；停留时间短或档位密，帧数要收一点，同时把帧频提上来，避免采到一半模型已经换档。开口段气流扰动强，多帧平均的收益更明显，但单帧曝光也得短，否则每帧都糊；闭口段流场稳，帧间离散度天然更小，可以适当减少帧数，把时间留给更多姿态档位。低速段姿态变化小，重点看重复性；高速段翼面振动和变形明显，重点看时序。

<a id="chinese-section-10"></a>

## 采样做偏的几种症状

| 症状 | 可能原因 | 处理 |
|---|---|---|
| 同档角度跳动大 | 模型未停稳或气流强 | 加等待、加帧数 |
| 换档后趋势不连续 | 缓存混入旧帧 | 换档清缓存 |
| 角度曲线被抹平 | 动态工况用多帧平均 | 改连续采集 |
| 各档结果都偏同向 | 标定或基准偏差 | 查标定与转换板 |

查到症状先别怪算法。同档跳动大，多半是模型还没稳住或气流太强；换档后趋势突然断一下，看看是不是缓存里混了上一档的尾帧；连续扫描时曲线过分平滑，往往是拿稳态的平均方法去处理动态过程；所有档位都朝一个方向偏，基本是标定或坐标基准的问题，多采帧只会把这个偏置算得更精。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出姿态档位与停留时间

把攻角、侧滑角档位和每档停留时间排出来，标出哪些是稳态档、哪些要连续扫。

### 2. 设定稳态判据与帧数

按气流强度和档位停留时间定每档帧数，明确帧间离散度超过多少要加采。

### 3. 布置采集与同步触发

高帧频、短曝光配合脉冲频闪，双测头同步触发，换档时清空采集缓存。

### 4. 逐档采集并现场核对

姿态锁定后先等稳定再连采多帧，现场看离散度，异常档补采或查支撑。

### 5. 统计解算与归档

稳态档做多帧平均并记录离散度，动态段改为逐帧时序解算，按工况归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在固定翼风洞里的定点批量采样，本质是把每个姿态的稳态值从气流噪声里捞出来：模型到位后自动连采多帧高清序列图像，配合双测头同步触发和高帧频短曝光，单档做平均、看离散度，再进下一档。成立条件有三个：试验姿态逐档调节、每档能停稳；帧频和曝光足以让单帧冻住姿态微调；频闪与触发让帧间照明和时序一致。边界也明摆着：多帧平均只能压随机扰动，压不掉标定偏差、基准偏置和反光；连续扫描、快速机动、颤振这类要看时序和频率的工况，平均反而有害；档位停留时间短到采不满几帧时，硬凑帧数没有意义。若试验只需一个准静态角度、单点与天平读数已经可信，或者在动态过程里硬套定点批量采样，这套配置不是配置过剩，就是不必要，不如改回单帧或连续采集。

<a id="chinese-section-13"></a>

## 常见问答

### 多帧平均为什么能压住气流扰动？

气流带来的标记点漂移方向随机，单帧看是抖动，多帧一平均就互相抵消；模型轻抖和光影噪声同理，但系统性的标定偏差不会因此消失。

### 每个姿态到底采多少帧合适？

看档位停留时间和流场稳定程度，没有固定数。先采一组看离散度，离散不收敛就加帧或等更久，收敛了再换档，别为了凑帧数拖长吹风。

### 姿态连续变化时还能这么采吗？

不能。连续扫描时模型本来就在动，多帧平均会把姿态角曲线抹平；应改为连续采集、逐帧解算，只有稳态档位才适合批量平均。

<a id="chinese-section-14"></a>

## 结语

定点批量采样解决的是一个朴素问题：风洞里的模型停着也会被气流吹得发飘，单帧读数不可信。多采几帧、取平均、看离散度，把随机扰动压下去，姿态参数才稳。它的适用面很清楚——稳态姿态、逐档调节、能停住；动态过程要换采样方式。配不配这套流程，先看工况停不停得住，再看单点数据够不够，别把稳态工艺硬套到动态试验上。

<a id="chinese-section-15"></a>

## 参考资料

[固定翼风洞三轴姿态 DIC 光学测试方案](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# One attitude, several frames: how fixed-point sampling filters tunnel gusts

## Contents

- [Executive answer](#english-section-1)
- [The sampling problem of stepped attitudes](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [The cadence of fixed-point batch sampling](#english-section-4)
- [Where tunnel gust disturbance comes from](#english-section-5)
- [How averaging filters random error](#english-section-6)
- [Repeatability and credibility](#english-section-7)
- [Steady averaging versus dynamic capture](#english-section-8)
- [Matching sampling settings to conditions](#english-section-9)
- [Symptoms of a mis-set sampler](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Fixed-wing attitude tests step the model one setting at a time, yet the tunnel still carries light gusts and tiny shake. A single frame records attitude and instant noise together, so solved angles jump. The source samples several high-definition frames at each fixed attitude and moves on only after the steady data is complete, averaging away random error from flow, shake and light-shadow noise. Steady attitudes suit averaging; continuous sweeps do not; a quasi-static test with trusted point data needs no complex sampling.

<a id="english-section-2"></a>

## The sampling problem of stepped attitudes

| Attitude trait | Sampling difficulty |
|---|---|
| Fine steps, dense settings | Short dwell per setting |
| Settling after each step | First frames still swaying |
| Continuous light gusts | Random noise in each frame |
| Stepwise angle changes | Settings must compare |

Attitude settings are frequent and angle steps fine. Dense settings squeeze the dwell time per step; after a step the actuator and flow need a few frames to settle; light gusts and shake add random noise to every frame. With one frame per setting, noise reads as motion and settings do not match up.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Output |
|---|---|---|
| Steady attitude data | Several frames per setting | One setting to average |
| Filter random error | Multi-frame statistics | Higher repeatability |
| Small deformation | High rate, short exposure | Trustworthy differences |
| Stepping | Automatic batch capture | Even cadence |
| Consistent timing | Synchronised heads | Same instant in both views |
| Stray light, shadows | Pulsed triggered strobe | Stable frame brightness |

Each frame must stand on its own. High frame rate and short exposure freeze trim and gust drift, so differences come from flow rather than blur. Pulsed strobe keeps illumination close, and synchronised heads match both views in one frame. Settings, exposure and triggering form one set; tuning one weakens averaging.

<a id="english-section-4"></a>

## The cadence of fixed-point batch sampling

| Stage | System action | Judgement |
|---|---|---|
| Attitude reached | Wait for settling | Setting locked |
| Batch capture | Shoot a frame series | Enough frames |
| Steady check | Read frame scatter | No abnormal shake |
| Step on | Clear buffer, capture | Settings unmixed |

After the model reaches a target angle and locks, wait a few frames to settle, then capture a high-definition series. Check scatter, drop outliers, confirm and step on. Clear the buffer between settings so tail frames do not leak into the next average.

<a id="english-section-5"></a>

## Where tunnel gust disturbance comes from

A tunnel is no still pool. Fan, guide vanes, wall boundary layer and model wake carry small turbulence; supports and actuators add tiny shake. On images this shows as marker drift and brightness ripple. One frame cannot tell attitude from disturbance; over several frames random parts cancel in the mean while systematic change stays. 

<a id="english-section-6"></a>

## How averaging filters random error

| Disturbance | On the image | Multi-frame treatment |
|---|---|---|
| Light gust | Small marker drift | Converges after averaging |
| Model shake | Angle jumps | Read scatter |
| Shadow ripple | Local brightness change | Smooth across frames |
| Random noise | Pixel-level jitter | Statistical suppression |

Averaging works on two levels. First, average solved results across frames so random drift cancels. Second, read scatter: small means a steady setting, large means gust or an unsettled model, calling for more frames or a support check. Averaging removes random error, never systematic bias from a moved mount or wrong datum.

<a id="english-section-7"></a>

## Repeatability and credibility

Repeatability and credibility differ. Repeatability means repeated captures at one attitude agree; credibility means the agreed value is true. Averaging mainly improves repeatability. Credibility rests on calibration, frame conversion and sync, which extra frames cannot repair. Check three things: small scatter within a setting, matching results when revisiting an angle, and acceptable disagreement between heads.

<a id="english-section-8"></a>

## Steady averaging versus dynamic capture

| Condition | Sampling | Reason |
|---|---|---|
| Steady attitude | Fixed-point frame average | Suppress random disturbance |
| Sweep | Frame-by-frame solving | Keep real change |
| Fast manoeuvre | High-rate series tracking | Catch transients |
| Flutter test | Continuous series, modal analysis | Keep frequency content |

Averaging is not always better. In steady tests the model holds at each angle, so averaging pays. During sweeps or fast manoeuvres it acts as a low-pass filter, flattening the attitude curve and missing peaks. Switch to continuous capture and frame-by-frame solving; flutter tests must keep timing and frequency content. Batch sampling is standard for steady tests only.

<a id="english-section-9"></a>

## Matching sampling settings to conditions

Long steady dwell allows more frames, where frame-to-frame agreement matters. Dense or short settings need fewer frames and a higher rate before the model steps on. Open-section disturbance makes averaging more rewarding, but exposure must still be short; closed-section flow is steadier, so fewer frames leave time for more settings.

<a id="english-section-10"></a>

## Symptoms of a mis-set sampler

| Symptom | Likely cause | Action |
|---|---|---|
| Large scatter in one setting | Unsettled model or gust | Wait longer, add frames |
| Break after stepping | Old frames in buffer | Clear buffer on step |
| Curve overly smooth | Averaging a moving case | Use continuous capture |
| All settings biased alike | Calibration or datum bias | Check target and plate |

Large scatter in a setting usually means an unsettled model or strong flow. A break after a step suggests old frames in the buffer. An over-smooth sweep curve means steady averaging on a moving case. All settings biased alike point to calibration or datum, which more frames only sharpen.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List attitude settings and dwell times

Map angle of attack and sideslip settings with dwell times; mark steady steps and sweeps.

### 2. Set the steady criterion and frame count

Choose frames per setting by flow and dwell, and set the scatter limit for more frames.

### 3. Arrange capture and synchronised triggering

Pair high rate and short exposure with pulsed strobe, sync both heads, clear buffer each step.

### 4. Capture step by step with site checks

Wait for lock, then capture several frames; read scatter on site and re-capture abnormal settings.

### 5. Solve statistically and archive

Average steady settings and log scatter; solve dynamic segments frame by frame and archive by condition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC fixed-point batch sampling lifts each steady attitude value out of flow noise: it captures several high-definition frames with synchronised heads and short exposure, averages each setting, reads scatter, steps on. Conditions: stepped attitudes that settle, frame rate and exposure that freeze fine trim, strobe and triggering that keep frames comparable. Boundaries are plain: averaging removes random disturbance, not calibration bias, datum offset or glare; continuous sweeps, fast manoeuvres and flutter need timing and frequency, where averaging harms. For one quasi-static angle or trusted point and balance data, or when batch sampling is applied to a dynamic run, the setup is over-configuration, and single frames or continuous capture cost less.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does averaging cancel gust disturbance?

Gust drift points in random directions, so it looks like shake in one frame and cancels in a mean; model shake and shadow noise behave alike, though calibration bias survives.

### How many frames should each attitude get?

No fixed count. Capture a group, read scatter, add frames or wait longer if scatter does not converge; do not stretch the blow to hit a frame count.

### Can continuous attitude changes be sampled this way?

No. In a continuous sweep the model is moving, and averaging flattens the angle curve; use continuous capture and frame-by-frame solving, keeping averaging for steady settings.

<a id="english-section-14"></a>

## Conclusion

Fixed-point batch sampling answers a plain problem: a model standing still in a tunnel still drifts in the flow, so one frame is not trustworthy. Several frames, a mean and a scatter read steady the attitude values. Scope: steady attitudes, stepped settings, a model that settles. Dynamic runs need another mode; ask whether the condition holds still and whether point data suffices.

<a id="english-section-15"></a>

## References

[Fixed-wing wind tunnel three-axis attitude DIC measurement](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
