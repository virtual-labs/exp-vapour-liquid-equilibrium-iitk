## **3. Theory of experiment**

### **3.1 Raoult’s law**

When a liquid mixture is in equilibrium with its vapour, temperature,
pressure and the fugacity of each component are equal in the two phases.
By the phase rule, $F = C - \pi + 2$; a binary two-phase system has two
degrees of freedom. Fixing *P* and *x*₁ therefore fixes *T* and *y*₁.
For an ideal-gas vapour (Dalton’s law, *p*<sub>i</sub> =
*y*<sub>i</sub>*P*) above an ideal liquid solution (similar, non-polar
molecules such as benzene and toluene), each partial pressure equals
*x*<sub>i</sub>$P_{i}^{sat}$, which is **Raoult’s law** \[1, 9\]:

$y_{i}P = x_{i}P_{i}^{sat}(T)\quad\quad(i = 1,2)$ (1)

The pure-component vapour pressure is given by the **Antoine equation**
\[10\] with the constants in Table 1:

$\ln\frac{P_{i}^{sat}}{kPa} = A_{i} - \frac{B_{i}}{T/^{\circ}C + C_{i}}$
(2)

Table 1. Antoine constants (*P* in kPa, *T* in °C) and normal boiling
points \[1\].

| **Component** | ***A*** | ***B*** | ***C*** | ***T*<sub>b</sub> (°C)** | **Range (°C)** |
|---------------|---------|---------|---------|--------------------------|----------------|
| Benzene (1)   | 13.7819 | 2726.81 | 217.572 | 80.1                     | 6 – 104        |
| Toluene (2)   | 13.9320 | 3056.96 | 217.625 | 110.6                    | 13 – 136       |

These constants reproduce the reference equations of state for benzene
\[11\] and toluene \[12\] within 0.21 % over 60–130 °C. Benzene’s vapour
pressure is 2.3–2.6 times that of toluene, so benzene is the more
volatile component.

### **3.2 Bubble point, dew point and phase diagrams**

The **bubble point** is where the first vapour bubble forms in a liquid.
The **dew point** is where the first liquid drop forms in a vapour. At
fixed *T*, summing Raoult’s law over both components gives a straight
bubble-pressure line:

$P_{bub} = x_{1}P_{1}^{sat} + x_{2}P_{2}^{sat}$ (3)

Inside the two-phase region, the coexisting compositions at a given
(*T*, *P*) are

$x_{1} = \frac{P - P_{2}^{sat}}{P_{1}^{sat} - P_{2}^{sat}},\quad\quad y_{1} = \frac{x_{1}P_{1}^{sat}}{P}$
(4)

and the dew-pressure curve is

$P_{dew} = \frac{1}{y_{1}/P_{1}^{sat} + y_{2}/P_{2}^{sat}}$ (5)

At fixed *P* (the usual case in distillation), the bubble and dew
temperatures are found iteratively from

$x_{1}P_{1}^{sat}(T) + x_{2}P_{2}^{sat}(T) = P$ (6)

$\frac{y_{1}P}{P_{1}^{sat}(T)} + \frac{y_{2}P}{P_{2}^{sat}(T)} = 1$ (7)

Figure 1 shows the resulting T–x–y diagram at 1 atm. Heating a liquid
with *z*₁ = 0.40 (line A→E), boiling starts at 95.1 °C with a first
vapour of *y*₁ = 0.622. It ends at 101.4 °C when the last drop, *x*₁ =
0.216, vaporises. Between these points, the fraction vaporised follows
from a mass balance, the **lever rule**:

$\frac{V}{F} = \frac{z_{1} - x_{1}}{y_{1} - x_{1}}$ (8)

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th><p><img src="/mnt/data/theory_media/media/image1.png"
style="width:3.45in;height:2.99994in"
alt="Figure 1. T–x–y diagram for benzene (1)–toluene (2) at 101.325 kPa. Curves: Raoult’s law; symbols: Geankoplis [2]. Line A→E is the heating path for z₁ = 0.40: B, bubble point; C, two-phase state at 98.25 °C (x₁ = 0.304, y₁ = 0.516, V/F = 0.45); D, dew point." /></p>
<p>Figure 1. T–x–y diagram for benzene (1)–toluene (2) at 101.325 kPa.
Curves: Raoult’s law; symbols: Geankoplis [2]. Line A→E is the heating
path for z₁ = 0.40: B, bubble point; C, two-phase state at 98.25 °C (x₁
= 0.304, y₁ = 0.516, V/F = 0.45); D, dew point.</p></th>
<th><p><img src="/mnt/data/theory_media/media/image3.png"
style="width:3.2in;height:3.11299in"
alt="Figure 2. x–y diagram at 101.325 kPa: Raoult’s law (solid), constant ᾱ₁₂ = 2.47 (dashed) and Geankoplis [2] (symbols)." /></p>
<p>Figure 2. x–y diagram at 101.325 kPa: Raoult’s law (solid), constant
ᾱ₁₂ = 2.47 (dashed) and Geankoplis [2] (symbols).</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### **3.3 Relative volatility and the x–y diagram**

The **K-value** and the **relative volatility** of benzene with respect
to toluene are \[3–6\]

$K_{i} = \frac{y_{i}}{x_{i}} = \frac{P_{i}^{sat}}{P}$ (9)

$\alpha_{12} = \frac{K_{1}}{K_{2}} = \frac{y_{1}/x_{1}}{y_{2}/x_{2}} = \frac{P_{1}^{sat}(T)}{P_{2}^{sat}(T)}$
(10)

Eliminating *y*₂ and *x*₂ gives the **constant-α equilibrium relation**
used in McCabe–Thiele and Fenske calculations:

$y_{1} = \frac{\alpha_{12}x_{1}}{1 + \left( \alpha_{12} - 1 \right)x_{1}}\quad\quad \Leftrightarrow \quad\quad x_{1} = \frac{y_{1}}{\alpha_{12} - \left( \alpha_{12} - 1 \right)y_{1}}$
(11)

At 1 atm, α₁₂ falls from 2.605 at the top of a column (80.1 °C) to 2.350
at the bottom (110.6 °C). The column average is taken as the geometric
mean:

${\alpha ‾}_{12} = = 2.47$ (12)

Table 2 and Figure 2 show that the calculated curve agrees with
literature data within 0.013 in *x*₁ and 0.009 in *y*₁. Directly
measured data for this system are compiled in the DECHEMA collection
\[14\].

Table 2. Calculated equilibrium compositions at 101.325 kPa compared
with Geankoplis \[2\], Table 11.1-1.

| ***T* (°C)** | ***x*₁, lit.** | ***x*₁, calc.** | ***y*₁, lit.** | ***y*₁, calc.** | **α₁₂** |
|--------------|----------------|-----------------|----------------|-----------------|---------|
| 85.05        | 0.780          | 0.767           | 0.900          | 0.894           | 2.558   |
| 90.05        | 0.581          | 0.570           | 0.777          | 0.769           | 2.513   |
| 95.05        | 0.411          | 0.401           | 0.632          | 0.623           | 2.470   |
| 100.05       | 0.258          | 0.253           | 0.456          | 0.452           | 2.430   |
| 105.05       | 0.130          | 0.125           | 0.261          | 0.254           | 2.391   |

Lowering the pressure lowers the boiling temperature and *raises* α₁₂
(Figure 3). For an equimolar liquid, α₁₂ is 3.01 at 20 kPa, 2.49 at 1
atm and 2.20 at 300 kPa.

<img src="/mnt/data/theory_media/media/image2.png"
style="width:6.5in;height:2.67861in"
alt="Figure 3. (a) α₁₂ along the 1 atm bubble curve from the Antoine equation (line) and reference equations of state [11–13] (symbols). (b) α₁₂ and bubble temperature of an equimolar liquid against total pressure." />

Figure 3. (a) α₁₂ along the 1 atm bubble curve from the Antoine equation
(line) and reference equations of state \[11–13\] (symbols). (b) α₁₂ and
bubble temperature of an equimolar liquid against total pressure.

### **3.4 Relative volatility and ease of separation**

The further α₁₂ is from 1, the further the x–y curve bows from the 45°
line, and the more enrichment each stage gives (Figure 4a). At α₁₂ = 1
(an azeotrope) the vapour and liquid have the same composition, and
distillation cannot separate them. The **Fenske equation** \[8\] gives
the minimum number of stages for a distillate *x*<sub>D</sub> and
bottoms *x*<sub>B</sub>:

$N_{\min} = \frac{\ln\left\lbrack \frac{x_{D}}{1 - x_{D}} \cdot \frac{1 - x_{B}}{x_{B}} \right\rbrack}{\ln{\alpha ‾}_{12}}$
(13)

For a 95 %/5 % split, benzene–toluene (ᾱ = 2.47) needs 6.5 stages, α =
1.5 needs 14.5 and α = 1.1 needs about 62 (Figure 4b). Separations with
α below about 1.1 are usually impractical by ordinary distillation \[5,
15\].

<img src="/mnt/data/theory_media/media/image4.png"
style="width:6.5in;height:3.08275in"
alt="Figure 4. (a) Constant-α x–y curves for α₁₂ = 1–8 (2.47* = benzene–toluene). (b) Fenske minimum stages against α₁₂ for three product purities." />

Figure 4. (a) Constant-α x–y curves for α₁₂ = 1–8 (2.47\* =
benzene–toluene). (b) Fenske minimum stages against α₁₂ for three
product purities.

**Limitation.** Raoult’s law applies only to nearly ideal mixtures at
low pressure. For non-ideal mixtures such as ethanol–water, an activity
coefficient *γ*<sub>i</sub> is added, which can produce an azeotrope
\[1, 7\]:

$y_{i}P = x_{i}\gamma_{i}P_{i}^{sat}(T)$ (14)
