---
title: "AST1440 — 原行星盘旋臂、垂直结构与辐射输运"
description: "用原行星盘的散射表面、掠入角、盘厚度和辐射输运解释近红外旋臂亮度，并比较毫米观测与合成图像。"
date: "2026-12-03"
tags: ["AST1440","Protoplanetary disks","Spiral arms","Radiative transfer","Synthetic observations"]
order: 23
draft: false
---

# AST1440 — 原行星盘旋臂、垂直结构与辐射输运

2026-12-03｜Presentation + Qual 预习｜中文讲解，英文术语

核心问题：**Do bright spiral arms really trace density waves?** 密度扰动更弱的旋臂，为什么可能在近红外观测中反而更亮？

本文将本次互动学习按物理逻辑整理，保留追问、公式、计算、论文结论与科研流程。图均为本次教学图的静态重绘（不是原始网页交互组件；也不是论文图或观测数据，除明确注明的数据重绘外）。PNG 可直接在 Markdown 中显示，SVG 可用于幻灯片。文中 H 为气体 pressure scale height，z_s 为散射表面高度；Chiang & Goldreich 原文分别用 h 与 H。所有 κ 均须说明是按尘埃质量还是总质量定义；本笔记默认按尘埃质量时与 ρ_dust 配套。

## 0. 选题与文献地图

老师的 [AST1440 网站](https://www.astro.utoronto.ca/~mhvk/AST1440/)；用户提供要求：正式报告 12–14 分钟，之后 5–7 分钟提问，重在 convey the physical essence。原先考虑 Spiegel (1957) 热弛豫及 Malygin et al. (2017) 盘湍流应用，后选择更直接关联 disk puff-up、density waves 和 synthetic observations 的方案 B。报告以物理问题为主线，而非三篇论文逐篇复述；不要求原创模拟或推导。

- [Chiang & Goldreich 1997, ApJ 490, 368](https://arxiv.org/abs/astro-ph/9706042)：Qual paper；被动盘的辐射平衡、flaring、two-layer model 和 SED。
- [Juhász et al. 2015, MNRAS 451, 1147](https://arxiv.org/abs/1412.3412)：二维流体与解析扰动，经三维 MCRT 比较 Σ 与 H 的扰动，主讲论文。
- [Dong et al. 2015, ApJL 809, L5](https://arxiv.org/abs/1507.03596)：三维流体、激波加热与合成散射光图像。
- 补充背景：[Andrews 2020](https://doi.org/10.1146/annurev-astro-031220-010302)、[RADMC-3D manual](https://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/manual_radmc3d/index.html)。备选方向 [Spiegel 1957](https://adsabs.harvard.edu/pdf/1957ApJ...126..202S) 与 [Malygin et al. 2017](https://arxiv.org/abs/1704.06786) 可之后另学，本文不把先前热扩散公式当成主报告内容。

## 1. 望远镜究竟测量什么？

流体模拟给出面密度 $\Sigma(r,\phi)=\int\rho\,dz$ 或三维密度、温度、速度；观测给出 $I_\nu(x,y)$（specific intensity，每单位投影面积、时间、频率和立体角的辐射能量）。从前者到后者必须通过 radiative transfer。

| 观测 | 来源 | 典型波段 | 主要物理信息 |
|---|---|---|---|
| Scattered light | 恒星光被小尘埃改变方向 | NIR H band 1.6–1.65 μm | 照明、表面形状、尘埃散射性质 |
| Thermal continuum | 尘埃自身热辐射 | 红外、ALMA mm/sub-mm | 温度、尘埃质量、opacity |
| Molecular line | 分子能级跃迁 | ALMA CO 等 | 气体温度、速度、丰度与激发 |

光子与尘埃相互作用包括 absorption（光子能量进入物质内能）和 scattering（改变方向，弹性散射近似保持频率）。直接通过不是相互作用。热再发射是吸收能量后以新光谱发光，不等同于散射。

质量消光系数 $\kappa_{\rm ext,\nu}=\kappa_{\rm abs,\nu}+\kappa_{\rm scat,\nu}$；单位 cm²/g。单次散射反照率 $\omega_\nu=\kappa_{\rm scat,\nu}/\kappa_{\rm ext,\nu}$ 是一次相互作用属于散射的概率。

光深（optical depth）为沿路径积累的无量纲消光：

$$
\tau_\nu=\int\rho\kappa_{\rm ext,\nu}\,ds,\qquad I_{\nu,\mathrm{direct}}=I_{\nu,0}e^{-\tau_\nu}.
$$

未发生相互作用概率 $e^{-\tau}$，至少一次相互作用概率 $1-e^{-\tau}$。对于均匀 albedo，首次吸收概率 $(1-e^{-\tau})(1-\omega)$，首次散射概率 $(1-e^{-\tau})\omega$，不是最终逃逸概率。τ=1 时 63.2% 至少一次相互作用；τ=5 时 99.3%。

![消光概率](/learning/radiation/disk-spiral-radiative-transfer/10_extinction.png)

例：固定入射束，τ=0.05 加倍至 0.1，相互作用比例从 4.88% 到 9.52%，近似加倍；τ=5 加倍至 10，从 99.33% 到 99.995%，几乎饱和。若 optically thin 且入射光场、尘埃性质、逃逸条件不变，散射亮度近似正比尘埃柱密度；若 optically thick，增加质量不再按比例增加可供散射的光子。实际几何和多次散射仍可能改变亮度。

## 2. Scattering surface 与两种光深

![不同恒星光线的单位光深点](/learning/radiation/disk-spiral-radiative-transfer/01_scattering_surface.png)

### 2.1 从哪里积分？为什么都是 1？（用户追问）

从恒星出发沿斜向目标点的直射光线积分：

$$
\tau_{\star,\nu}(r,z)=\int_{\rm star}^{(r,z)}\rho_d\kappa_{\rm ext,\nu}\,ds.
$$

沿同一条光线 $d\tau/ds\ge0$，绝不是处处等于 1。不同角度的光线分别到达单位光深的位置；把这些点连起来，得到近似的 scattering surface（光学等值面）。贴近 midplane 的光线通常更快达到 τ=1，更高处的光线可能在更远处达到，也可能永远达不到。τ=1 并非实体边界，散射实际发生在一段空间范围内。

散射表面不等于 pressure scale height，也不等于观测方向的 photosphere。对 face-on observer，垂直光深：

$$
\tau_\perp(r,z)=\int_z^\infty \kappa_{\rm ext,\nu}\rho_d(r,z')\,dz'.
$$

### 2.2 为什么 grazing angle 小时恒星光更难穿透？

Grazing angle α 是入射光与局部表面切平面的夹角。局部平行平板、忽略径向变化且局部法向近似垂直时 $ds=dz/\sin\alpha$（严格说 dz 为局部法向距离），故

$$
\tau_\star\simeq\tau_\perp/\sin\alpha,\qquad\tau_\star(z_s)=1\Rightarrow\tau_\perp(z_s)\simeq\sin\alpha.
$$

例 α=0.05 rad，τ_star ≈20 τ_perp，散射表面处垂直光深约 0.05。固定密度结构，α 越小，则单位入射光深处越高、越稀薄；但截获的光反而越少。注意全局真实盘应沿实际射线路径积分，不把此局部近似当成精确解。

### 2.3 增加密度会怎样？（Q1–Q3）

Q1：尘埃密度整体乘 2、H 不变，原 z_s 处 τ_star 由 1 变 2（如果整个入射路径的密度一起加倍）。要重新找到 τ=1 就要移向更高的稀薄区域。仅局部加倍时路径上的变化不一定恰为 2。

Q2：亮度不一定加倍，原因是光学厚区域截获光子饱和，还取决于几何、albedo、散射角及出射光深。

Q3：在通常光学厚模型中，固定 Σ 增加 H 会提高散射表面；midplane 密度却下降。后面定量推导。

## 3. Chiang & Goldreich 1997：几何、照明、flaring

### 3.1 为什么一个局部位置可以定义一个 grazing angle？（用户追问）

点光源近似下，给定盘面位置 P，恒星到 P 的直线唯一，局部切平面也唯一，故 α(r,φ) 确定。轴对称盘只依赖 r；足够小的区域可视为平面，光线近似平行。真实恒星有有限角尺寸，需要对可见恒星表面的入射贡献积分。

![投影面积](/learning/radiation/disk-spiral-radiative-transfer/02_projected_area.png)

若盘面实际面积 A=LW，垂直于光线的投影面积为 $A\sin\alpha$。恒星通量（薄盘近似距离 r） $F_\star=L_\star/(4\pi r^2)$，截获功率 $P=F_\star A\sin\alpha$，于是

$$
F_{\rm irr}=F_\star\sin\alpha\simeq \frac{L_\star}{4\pi r^2}\alpha.
$$

在小角度、直接照明、固定反照率、散射相函数、观测投影及逃逸概率的近似下，$I_{\rm scat}\propto\alpha/r^2$。例：同 r、同 Σ 的局部区域 α=2° 与 6°，比值 $\sin6^\circ/\sin2^\circ\simeq2.995$，约 3 倍。小 α 时单个光子穿过更长路径，但每单位表面截获的光子少；二者不矛盾。

### 3.2 表面几何

小斜率、点光源：切线倾角约 $dz_s/dr$，入射射线倾角约 $z_s/r$。

$$
\alpha\simeq\frac{dz_s}{dr}-\frac{z_s}{r}=r\frac{d}{dr}\left(\frac{z_s}{r}\right).
$$

非轴对称盘使用径向偏导，精确 3D 计算需要表面法向、距离和可见性。CG97 Eq. (5) 还包括有限恒星半径项 $0.4R_\star/r$。

用户推导：若 $z_s=Ar^\beta$，则 $\alpha=A(\beta-1)r^{\beta-1}=(\beta-1)z_s/r$。

![三种相对厚度](/learning/radiation/disk-spiral-radiative-transfer/04_flaring.png)

β=1 时 α=0（不仅是常数），即 constant opening angle；点光源光线与表面平行。β>1 为 flared geometry，能截获直射光；β<1 表面背向恒星，可能被内盘遮挡。负 α 不是负通量；实际遮挡需检查内侧盘面。真正平坦盘有限恒星大小仍提供少量辐照。

### 3.3 局部隆起与阴影

![隆起与阴影](/learning/radiation/disk-spiral-radiative-transfer/03_puff_shadow.png)

设 $z_s=z_{s,0}+\delta z_s$，则

$$
\delta\alpha=\frac{d\delta z_s}{dr}-\frac{\delta z_s}{r}.
$$

径向宽度 w ≪ r 的局部扰动，斜坡上 $|\delta\alpha|\sim\delta z_s/w$。最高点不一定最亮；朝星侧斜坡更容易截获光，背星侧可能处于阴影。密度峰、最高点和亮度峰可以不同位置。

![相同隆起高度，不同宽度](/learning/radiation/disk-spiral-radiative-transfer/13_puff_width.png)

问：温度变 2T，H 和 z_s（固定 z_s/H）都变 √2，亮度是否 √2？缺少局部斜率和遮挡信息。仅整个盘面按同一比例放大时，在点光源小角度模型中 α 才同倍增加。

## 4. Two-layer model 与自洽温度（Qual 核心）

![Two-layer disk](/learning/radiation/disk-spiral-radiative-transfer/05_two_layer.png)

Passive disk：忽略黏滞等内部热源，以恒星辐照为主要能量来源。表层尘埃直接吸收恒星光，向外与向内重新发射红外（理想各向同性下约各半）；内部主要被再处理辐射加热。表层 superheated dust 较热，还因为短波吸收效率与长波发射效率不同。Radiative equilibrium 是吸收功率等于发射功率；radiative reprocessing 是吸收后以不同光谱重新辐射。

在内部对热辐射光学厚、灰近似且固定再处理比例的区域：

$$
T^4\propto\alpha r^{-2}.
$$

设 $z_s=\eta H$ 且 η 固定（CG 原文约取 4，详细模型可变），幂律 flared disk 忽略有限恒星项：$\alpha\propto H/r$。垂直等温理想气体 $c_s\propto T^{1/2}$，$\Omega_K\propto r^{-3/2}$，所以

$$
H=c_s/\Omega_K\propto T^{1/2}r^{3/2},\quad \alpha\propto T^{1/2}r^{1/2}.
$$

代入：$T^4\propto T^{1/2}r^{-3/2}\Rightarrow T^{7/2}\propto r^{-3/2}$，最终

$$
\boxed{T\propto r^{-3/7}},\qquad\boxed{H/r\propto r^{2/7}}.
$$

CG97 Eq. (14a–b)：特定模型在约 0.4–84 AU 得此标度；原文 H 为 photosphere height。84–209 AU 内温度近常数，之后另一个幂律；不能套用于所有盘。该论文亦研究 SED，即光谱能量分布；表层对较短波段热红外贡献大，face-on 可见尘埃发射特征。详细 SED 积分不是本次报告重点。

用户答题：若 $T\propto r^{-q}$，$H\propto r^{(3-q)/2}$，$H/r\propto r^{(1-q)/2}$，固定 z_s/H 时 q<1 才 flaring。全部正确。

![不同温度标度](/learning/radiation/disk-spiral-radiative-transfer/06_temperature_scalings.png)

Flat disk 有限恒星大小 α∝r⁻¹，T∝r⁻³/⁴；恒定 α，T∝r⁻¹/²；自洽 flared，T∝r⁻³/⁷。图统一归一化 300 K@1 AU，不是原文真实数值。几何决定照明，照明决定温度，温度决定压力支撑和几何；整体变厚不保证每一点的 α 都增大。

## 5. Gaussian 垂直密度分布从何而来？（用户追问）

假设几何薄盘 z≪r、恒星引力主导、忽略自引力、垂直无加速度、垂直等温、理想气体。垂直重力 $g_z=-GM_\star z/(r^2+z^2)^{3/2}\simeq-\Omega_K^2z$，$\Omega_K^2=GM_\star/r^3$。

受力平衡 $-dP/dz+\rho g_z=0$；等温状态方程 $P=\rho c_s^2$，$c_s^2=k_BT/(\mu m_p)$。

$$
c_s^2\frac{d\rho}{dz}=-\rho\Omega_K^2z,\quad \frac{d\rho}{\rho}=-\frac{\Omega_K^2}{c_s^2}z\,dz.
$$

从 midplane 积分：

$$
\ln(\rho/\rho_0)=-\frac{\Omega_K^2z^2}{2c_s^2},\quad H\equiv c_s/\Omega_K,\quad\rho=\rho_0e^{-z^2/(2H^2)}.
$$

面密度定义与标准 Gaussian integral：

$$
\Sigma=\int_{-\infty}^{\infty}\rho(z)dz=\rho_0H\int_{-\infty}^{\infty}e^{-u^2/2}du=\sqrt{2\pi}H\rho_0.
$$

因此 $\boxed{\rho(z)=\Sigma/(\sqrt{2\pi}H)\,e^{-z^2/(2H^2)}}$。延伸到无穷积分是薄盘 Gaussian 模型归一化，真实盘高处可能偏离。尘埃采用同样 H 还要求小颗粒充分耦合。

![质量守恒](/learning/radiation/disk-spiral-radiative-transfer/09_mass_conservation.png)

如果只改 H 而保持 Σ，必须令 $\rho_0\propto H^{-1}$；否则人为增加总质量。用户答题：温度 4 倍 → H 2 倍、midplane density 1/2（正确）。固定原高度 z=4H，局部密度比 $\frac12 e^6\simeq202$，不是亮度比。真实激波可偏离垂直静力平衡，不能仅用 Gaussian 描述动态三维结构。

## 6. Juhász 2015：为什么 H 比 Σ 更敏感？

![Gaussian profiles](/learning/radiation/disk-spiral-radiative-transfer/07_gaussian_profiles.png)

控制变量 A：$\Sigma'=(1+\epsilon_\Sigma)\Sigma$，H 不变，则 $\rho'/\rho=1+\epsilon_\Sigma$，任何高度都是同一比例。

控制变量 B：$H'=(1+\epsilon_H)H$，Σ 不变，将两条 Gaussian 公式相除：

$$
\frac{\rho'}{\rho}=\frac{H}{H'}\exp\left(\frac{z^2}{2H^2}-\frac{z^2}{2H'^2}\right)=\frac{1}{1+\epsilon_H}\exp\left[\frac{z^2}{2H^2}\left(1-\frac{1}{(1+\epsilon_H)^2}\right)\right].
$$

对应 Juhász §4.2.2 Eq. (6)。H 进入指数、Σ 只进入系数。在固定原始物理高度计算（不是固定新的 z/H'）。

![密度比](/learning/radiation/disk-spiral-radiative-transfer/08_density_ratio.png)

| z/H₀ | Σ+20% | H+20% |
|---:|---:|---:|
| 0 | 1.20 | 0.833 |
| 1 | 1.20 | 0.971 |
| 2 | 1.20 | 1.535 |
| 3 | 1.20 | 3.296 |
| 4 | 1.20 | 9.604 |
| 5 | 1.20 | 37.98 |

原文给出约 8 倍的量级；精确按上述假设代入为约 9.6，讲 an order of magnitude 即可。之前聊天个别末位数字已统一按公式重算。不是散射亮度比。

小扰动：取对数 $\ln\rho=\ln\Sigma-\ln H-z^2/(2H^2)-\ln(2\pi)/2$，固定 z 微分：

$$
\boxed{\frac{\delta\rho}{\rho}\simeq\frac{\delta\Sigma}{\Sigma}+[(z/H)^2-1]\frac{\delta H}{H}}.
$$

z=4H 时 H 的线性响应系数 15；在高空即使 ε_H 看似小也可能需要有限扰动精确式，不要用线性式计算 20% 的结果。

### 6.1 散射表面高度的补充解析模型

局部平板，固定 α 与 opacity：

$$
\tau_\star(z)\simeq\frac{\kappa}{\sin\alpha}\int_z^\infty\rho(z')dz'=\frac{\kappa\Sigma}{2\sin\alpha}\operatorname{erfc}\left(\frac{z}{\sqrt2H}\right).
$$

$\operatorname{erfc}(x)=2/\sqrt\pi\int_x^\infty e^{-u^2}du$ 为 Gaussian 尾积分。设 τ=1：

$$
\operatorname{erfc}(z_s/(\sqrt2H))=2\sin\alpha/(\kappa\Sigma).
$$

Σ 增大时 z_s 上移但高空 Gaussian 尾下降很快；固定 α、Σ、κ 增大 H 时 z_s/H 不变（因此 z_s 同比例增大）。实际 α 会自洽变化；这是教学补充，不是论文完整 3D 辐射输运。

### 6.2 论文定量结果及 PSF

[Juhász 原文 Figure 4，arXiv PDF 第 7 页](https://arxiv.org/pdf/1412.3412#page=7)：左列 a–d 改 Σ，右列 e–h 改 H（不是两行）。在 140 pc、0.06 arcsec Gaussian PSF 的特定模型中，旋臂可见所需扰动约 δΣ/Σ=3.5（总 Σ=4.5 倍）、δH/H=0.22（总 H=1.22 倍）。不能当普适阈值。H-band 1.65 μm，full Stokes，PI=√(Q²+U²)，700 pixels、250 AU、i=10°；thermal 1.6×10⁸ photon packets，H-band 6×10⁷。原始 hydro 用 FARGO，解析/2D 密度重建后用 RADMC-3D。

![PSF](/learning/radiation/disk-spiral-radiative-transfer/16_psf.png)

PSF（point spread function）描述点光源成像；有限分辨率稀释窄旋臂对比。140 pc×0.06″=8.4 AU。原文 Fig. 5/6 可辅助看剖面和分辨率；报告优先 Fig. 4。

## 7. 为什么 NIR 是散射光，ALMA continuum 是热辐射？（用户追问）

Wien 位移定律 $\lambda_{\max}T=2898\ \mu\mathrm m\,\mathrm K$（B_λ 的峰）。4000 K 恒星峰 0.72 μm，1000 K 内盘 2.9 μm，30 K 外盘峰 96.6 μm。NIR 外盘主要散射恒星提供的光子，不需要尘埃本身很热。

![Planck spectra](/learning/radiation/disk-spiral-radiative-transfer/11_planck_spectra.png)

Planck 函数 $B_\nu=2h\nu^3/c^2\,[e^{h\nu/(k_BT)}-1]^{-1}$，$x=h\nu/k_BT=hc/(\lambda k_BT)$。x≫1 为 Wien 指数压制；x≪1 才是 RJ，$B_\nu\simeq2\nu^2 k_BT/c^2$。ALMA 是毫米/亚毫米干涉阵列；常见 Band 6 约 1.3 mm、Band 7 约 0.87–0.88 mm。

| 波长 | hc/(λk_B) | x at 30 K |
|---|---:|---:|
| 1.6 μm | 8992 K | 299.7 |
| 100 μm | 144 K | 4.80 |
| 0.87 mm | 16.5 K | 0.55 |
| 1.0 mm | 14.4 K | 0.48 |
| 1.3 mm | 11.1 K | 0.37 |

光子温度尺度不是最低温度门槛。30 K 外盘峰在远红外，ALMA 探测长波尾；RJ 在 x≈0.4–0.5 仍有误差。内盘可以有 NIR thermal emission，毫米波也可能有显著 dust self-scattering。恒星毫米波相对弱，且整个盘大量尘埃能辐射。

NIR 深处仍能散射，但直射恒星光已被表层大量消光。ALMA opacity 通常低，若沿 LOS 光学薄则可见整个尘埃柱；光学厚时同样看不见深处。不同粒径尘埃可能空间分布不同。

### 7.1 热辐射与多波段退化

纯吸收/热发射、等温、无背景的 formal solution：$I_\nu=B_\nu(T)(1-e^{-\tau_\nu})$。光学薄时 $I_\nu\simeq\kappa_{\rm abs,\nu}\Sigma_d B_\nu(T_d)$（face-on）。RJ 再近似 $I_\nu\propto\kappa_{\rm abs,\nu}\Sigma_dT_d$。温度和 opacity 必须约束，才可推断质量。

用户 Q：近红外亮旋臂而 mm 不明显，更倾向 H 扰动，但不是唯一答案。H 增加 20% → T 增加 44%（不是 √1.2−1）；尘埃与气体热耦合且 RJ 时，固定 Σ 也可有 44% mm 增亮；精确用 Planck 比值。Juhász Fig. 8 用 880 μm、匹配 0.06″ PSF，并将 H 扰动模型的 dust T 乘 $(1+\delta H/H)^2$ 后 ray tracing；同等 NIR 对比下，其 mm 特征弱。[Fig. 8，PDF 第 10 页](https://arxiv.org/pdf/1412.3412#page=10)。不能忽略温度、dust trapping/settling、散射、光深、灵敏度及分辨率等退化。

![多波段概念对照](/learning/radiation/disk-spiral-radiative-transfer/17_multiband_toy.png)

## 8. Dong 2015：从密度波到三维隆起

行星引力扰动气体，激发内外 spiral density waves。非线性压缩波可变陡形成 shock；thermal mass $M_{\rm th}=M_\star(H/r)^3$ 衡量行星引力与气体压力支撑的竞争。M_p≳M_th 时波可在几个 H 内 shock；较小行星也可在更远处 shock。

![EOS 与隆起](/learning/radiation/disk-spiral-radiative-transfer/15_shock_puff.png)

Locally isothermal：$P=c_s^2(r)\rho$，T 被指定，激波热量不保留。Adiabatic：$P=(\gamma-1)\rho u$，u 为单位质量内能；无显式热损失，激波可不可逆地将动能转化为内能并产生熵。绝热并非等温或等熵（激波例外）。热压抵抗压缩，可能降低 Σ 对比，却使垂直结构更强；hydraulic effects 亦可能参与。不能假定 shock 附近垂直静力平衡。

原文 §2：Athena++，3D spherical grid 256×128×688，r=15–150 AU，θ=π/2±0.6，φ=0–2π；T∝r⁻¹/²，Σ∝r⁻¹，H/r=0.1 at 50 AU，α_SS=10⁻⁴，γ=1.4，1/6 M_J，50/125 AU 轨道；MCRT 使用 Whitney et al. (2013) code，H-band 1.6 μm（不是 RADMC-3D）。α_SS 为黏滞参数，不是 grazing angle。

![Dong Table 1 重绘](/learning/radiation/disk-spiral-radiative-transfer/14_dong_table1.png)

原文 Table 1，1ISO50 vs 1ADI50，外侧 primary arm、1 M_J @50 AU：峰值 Σ enhancement 49% vs 28%，卷积图像峰值亮度 10% vs 20%。两者密度和亮度对比相对各自定义的背景；1 M_J 外臂在观测中总体难探测，6 M_J 模型可以更明显。内臂和外臂几何、可见性不同；不能用这组结果普遍断言所有绝热盘都更亮。

[Fig. 1，PDF 第 13 页](https://arxiv.org/pdf/1507.03596#page=13)；[Fig. 2，第 14 页](https://arxiv.org/pdf/1507.03596#page=14)。密度、原始 PI、PSF 后图像。

三篇论文的因果链：planet-induced wave → shock heating / vertical motions → atmospheric density and scattering geometry → intercepted starlight → scattered-light intensity。温度、密度和亮度峰不必一致。

## 9. 从 Athena++ 到 synthetic observations

![workflow](/learning/radiation/disk-spiral-radiative-transfer/20_workflow.png)

用户答：有资源选 B（三维），理由修正：二维也可以重建后做散射与热辐射，关键是三维才能自洽处理 shock 的垂直运动。若三维密度已知，不需额外指定 H 来重建；需要 dust model、dust T、stellar spectrum、abs/scat opacity、phase function、viewing geometry。简单小尘埃模型 $\rho_d=0.01\rho_g$，但 mm grains 未必与气体充分混合。$T_g=\mu m_p P/(k_B\rho_g)$ 需要物理单位。气体温度不一定等于尘埃温度。

### 9.1 Radiative transfer 方程与路径（用户追问）

$$
\frac{dI_\nu}{ds}=-\rho_d\kappa_{\rm ext,\nu}I_\nu+j_{\rm therm,\nu}+j_{\rm scat,\nu}.
$$

$\alpha_\nu=\rho_d\kappa_{\rm ext,\nu}$ 为单位长度消光系数（非掠入角）。$j_{\rm therm}=\rho_d\kappa_{\rm abs,\nu}B_\nu(T_d)$。散射的源项对所有入射方向积分：

$$
j_{\rm scat}(\mathbf n)=\rho_d\kappa_{\rm scat,\nu}\int_{4\pi}p_\nu(\mathbf n',\mathbf n)I_\nu(\mathbf n')d\Omega'.
$$

p 为对出射立体角归一化的 phase function；偏振需要 Stokes 与 scattering matrix，标量公式只用于解释。散射是 non-local problem，局部辐射依赖其他位置和方向。

![散射两条路径与热辐射](/learning/radiation/disk-spiral-radiative-transfer/12_two_paths.png)

点光源直接照明、单次散射：

$$
dI_{\nu,\rm scat}=\frac{L_{\star,\nu}}{4\pi d^2}e^{-\tau_\star}\rho_d\kappa_{\rm scat,\nu}p_\nu(\theta)e^{-\tau_{\rm obs}}ds_{\rm LOS}.
$$

d 是星到散射点距离；θ 是入射与出射光方向夹角。两段路径分别计算 τ_star 与 τ_obs；不是沿星光方向生成图像。

温度已知、忽略散射源项的直接热辐射贡献：

$$
I_{\nu,\rm therm}=\int_{\rm LOS}\rho_d\kappa_{\rm abs,\nu}B_\nu(T_d)e^{-\tau_{\rm obs}}ds.
$$

若完全忽略散射，τ_obs 用吸收光深；若只计算未再次散射的热贡献，使用消光光深。热发射通常各向同性。星光加热已在 T_d 中，不需额外乘 e⁻τ_star。**两个波段最终沿同一观测方向 ray trace；仅 face-on 才垂直盘面。** 倾斜观测改变出射路径和散射角。

### 9.2 Monte Carlo radiative transfer (MCRT)

MCRT 用大量 photon packets（能量包）统计非局域辐射场。每次相互作用：从 uniform ξ∈(0,1) 采样自由传播光深，$P(\tau_{event}>\tau)=e^{-\tau}$，反演为 $\tau_{event}=-\ln\xi$。均匀介质 $s=-\ln\xi/(\rho_d\kappa_{ext})$；非均匀介质沿网格积分直到该光深。再用独立均匀随机数与 albedo 比较选择散射/吸收；散射方向由 phase function 采样。吸收能量进入热平衡计算，具体算法可重新发射能量包。

![光子随机路径](/learning/radiation/disk-spiral-radiative-transfer/18_monte_carlo.png)

![相函数示意](/learning/radiation/disk-spiral-radiative-transfer/19_phase_function.png)

Henyey–Greenstein 是各向异性散射的示例，g=⟨cos θ⟩；g=0 各向同性，g>0 向前散射，g<0 后向散射。标准 $p(\theta)=(1-g^2)/[4\pi(1+g^2-2g\cos\theta)^{3/2}]$，图各自峰值归一化，不是相对散射概率。真实偏振尘埃可用完整 Mie/scattering matrix。

### 9.3 尘埃温度与 ray tracing

纯辐射平衡（忽略气尘热交换等附加热源）：

$$
4\pi\int\kappa_{\rm abs,\nu}J_\nu d\nu=4\pi\int\kappa_{\rm abs,\nu}B_\nu(T_d)d\nu.
$$

$J_\nu=(4\pi)^{-1}\int I_\nu d\Omega$，两边为单位尘埃质量吸收/发射功率。若关心 shock heating，纯辐射平衡后处理可能丢失气体加热，需评估气尘热耦合或指定物理一致的 T_d。后处理不反向修改 hydro。

Ray tracing：每个像素对应一条 LOS，将分段常系数的形式解串联：

$$
I_{\rm out}=I_{\rm in}e^{-\Delta\tau}+S_\nu(1-e^{-\Delta\tau}),\qquad S_\nu=j_\nu/\alpha_\nu.
$$

MCRT 求温度/散射源项，ray tracing 产生像素亮度（算法实现可有不同策略）。

### 9.4 RADMC-3D 实操路线

同一 hydrodynamic snapshot 可以生成 NIR 和 mm 图，无需重新运行 hydro；不是把一张图转换为另一张图。模型的 λ-dependent opacity 与 source function 决定哪种辐射机制主导。小尘埃与毫米尘埃可以分别建模。

读取 .athdf 的 rho、press，转换单位为 CGS，正确处理坐标、cell ordering 与 AMR。必要输入：`amr_grid.inp`, `dust_density.inp`, `stars.inp`, `dustopac.inp`, `dustkappa_*.inp` 或 `dustkapscatmat_*.inp`, `wavelength_micron.inp`, `radmc3d.inp`。配置完整散射矩阵与 scattering mode 才能输出 Stokes。

```bash
radmc3d mctherm
radmc3d image lambda 1.65 incl 0 npix 512 sizeau 300 stokes nostar
mv image.out image_NIR.out
radmc3d image lambda 1300 incl 0 npix 512 sizeau 300 noline
mv image.out image_ALMA.out
```

`mctherm` 求 `dust_temperature.dat`；同一物理模型不需按每个成像波长重算温度，但散射场随波长变化。`incl 0` face-on；`lambda` 单位 micron；`nostar` 去除星的直接成像；`noline` 关闭谱线；`stokes` 输出 I,Q,U,V。命令仅示范，未用真实 snapshot 测试。参见 [成像官方文档](https://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/manual_radmc3d/imagesspectra.html)。谱线另需速度、分子丰度、能级布居、LTE/non-LTE 处理。

仪器响应：NIR PSF、coronagraph/noise；ALMA 严格需 uv sampling、噪声、图像重建（CASA），简单 Gaussian beam 仅为近似。做多波段比较要匹配空间分辨率、考虑灵敏度与标定。

## 10. Presentation 与 Qual 自测

正式讲述 13 分钟：真实旋臂/问题 → NIR vs mm → optical surface 与 α → Gaussian 密度响应 → Juhász Fig.4 → Dong 3D → Fig.8 多波段 → MCRT workflow → summary。详细英文讲述与 backup 见独立报告 ZIP。以下为备考问答（自拟，不是实际 qual 原题）。

1. **What is the difference between a scattering surface and a pressure scale height?** The former is approximately the locus of unit stellar-ray extinction optical depth; the latter characterizes the vertical pressure-supported gas distribution.
2. **Why does doubling the density not necessarily double scattered light?** In optically thick regions the intercepted beam is already nearly fully extinguished. Additional dust changes the optical surface, illumination and escape probabilities rather than proportionally adding incident photons.
3. **Why does scale height matter so much?** For a Gaussian atmosphere, at fixed z the logarithmic response to H is (z/H)^2−1. A small increase in H can strongly increase high-altitude density and move the optical surface.
4. **Why can adiabatic spirals be brighter despite smaller density contrast?** Shock heating and three-dimensional motions can enhance vertical structure, increasing intercepted starlight. Surface density and scattered brightness are not equivalent.
5. **Does ALMA directly trace dust mass?** Only approximately in optically thin emission with known opacity and temperature; scattering, optical depth, dust distribution and instrument response may complicate inference.
6. **Why not use only 2D hydro?** A prescribed Gaussian vertical reconstruction misses non-hydrostatic shock motions and thermal effects. It can still be useful for controlled tests.
7. **How are synthetic observations made?** Map a snapshot to dust densities and opacities, define radiation sources, solve dust temperatures and scattering sources, ray trace along the chosen LOS at each wavelength, and apply instrument response.
8. **Which optical depth defines the optical surface?** The stellar incident path, not the vertical LOS; both are needed to predict scattered intensity.
9. **Why can an optically thick disk be bright in scattered light?** Its upper atmosphere intercepts starlight while outgoing scattered photons may escape along a much shorter optical path.
10. **What assumptions give the 3/7 temperature power law?** Passive irradiation, flared point-source geometry, fixed optical-to-pressure height ratio, vertical hydrostatic equilibrium, and thermal optical thickness of the interior.

## 11. 必记公式与物理结论

| 公式 | 条件/意义 |
|---|---|
| τ=∫ρκds，I_dir=I₀e⁻τ | 消光直射光；注意积分路径 |
| κ_ext=κ_abs+κ_scat，ω=κ_scat/κ_ext | 一次相互作用性质 |
| τ_star(z_s)≈1 | 散射表面的近似定义 |
| τ_star≈τ_perp/sin α | 局部平行平板 |
| α≈dz_s/dr−z_s/r | 小斜率、点光源；有限星修正另加 |
| F_irr≈L★α/(4πr²) | 直接照明、小 α |
| H=c_s/Ω_K | 薄盘、等温垂直平衡 |
| ρ=Σ/(√(2π)H) exp(−z²/2H²) | Gaussian profile，质量守恒 |
| δρ/ρ≈δΣ/Σ+[(z/H)²−1]δH/H | 固定 z，小扰动 |
| T∝r⁻³/⁷，H/r∝r²/⁷ | CG 特定被动盘区域 |
| I_mm≈κ_absΣ_d Bν(T_d) | 光学薄 face-on，忽略散射 |
| τ_event=−ln ξ | 指数自由光深采样 |
| dI/ds=−α_ν I+j_therm+j_scat | 标量辐射输运 |

**三句话：** Bright spirals do not necessarily trace strong density waves. Vertical structure changes stellar illumination. Multi-wavelength radiative transfer connects hydro to what is actually observed.

## 12. 核对与范围

论文全文文本已核对：CG97 Eq. (14a–b)、Juhász Fig.4/Fig.8 及模型设置、Dong Table 1 和 §2；CG97 相关 PDF 页成功查看，Juhász/Dong PDF 截图与下载失败，故不嵌入伪造论文图。相关原文精确链接已给出。教材 RL 关联以主题为主：Chapter 1 的 specific intensity、transfer、thermal radiation、scattering；Chapter 2 的 polarization。此前聊天中具体 RL 页码/公式号未在此次打包中逐项验证，不作为精确定位引用；无指定 RL 习题，故这里不虚构习题。全部教学图为静态重绘，聊天中的滑块与随机交互不保留。本文件是按主题整理的完整核心学习笔记，不是逐字聊天记录；初期备选 Spiegel 主题仅记录选题背景。
