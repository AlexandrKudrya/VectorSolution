# Задача 10

## Условие

Докажите, что сумма квадратов медиан треугольника составляет $\frac{3}{4}$ от суммы квадратов его сторон.

## Решение

Пусть $B$ — начало координат, $\vec{BA} = \mathbf{a}$, $\vec{BC} = \mathbf{c}$.

Тогда $A = \mathbf{a}$, $C = \mathbf{c}$, $B = \vec{0}$.

**Середины сторон:**

- $M_A$ (середина $BC$) $= \frac{\mathbf{c}}{2}$
- $M_B$ (середина $AC$) $= \frac{\mathbf{a}+\mathbf{c}}{2}$
- $M_C$ (середина $AB$) $= \frac{\mathbf{a}}{2}$

**Квадраты длин медиан:**

$$m_a^2 = |AM_A|^2 = \left|\frac{\mathbf{c}}{2} - \mathbf{a}\right|^2 = |\mathbf{a}|^2 - \mathbf{a}\cdot\mathbf{c} + \frac{|\mathbf{c}|^2}{4}$$

$$m_b^2 = |BM_B|^2 = \left|\frac{\mathbf{a}+\mathbf{c}}{2}\right|^2 = \frac{|\mathbf{a}|^2 + 2\mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2}{4}$$

$$m_c^2 = |CM_C|^2 = \left|\frac{\mathbf{a}}{2} - \mathbf{c}\right|^2 = \frac{|\mathbf{a}|^2}{4} - \mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2$$

**Сумма квадратов медиан:**

$$m_a^2 + m_b^2 + m_c^2 = |\mathbf{a}|^2 - \mathbf{a}\cdot\mathbf{c} + \frac{|\mathbf{c}|^2}{4} + \frac{|\mathbf{a}|^2}{4} + \frac{\mathbf{a}\cdot\mathbf{c}}{2} + \frac{|\mathbf{c}|^2}{4} + \frac{|\mathbf{a}|^2}{4} - \mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2$$

$$= \frac{3}{2}|\mathbf{a}|^2 - \frac{3}{2}\mathbf{a}\cdot\mathbf{c} + \frac{3}{2}|\mathbf{c}|^2$$

**Квадраты длин сторон:**

$$AB^2 = |\mathbf{a}|^2, \quad BC^2 = |\mathbf{c}|^2, \quad AC^2 = |\mathbf{a} - \mathbf{c}|^2 = |\mathbf{a}|^2 - 2\mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2$$

$$AB^2 + BC^2 + AC^2 = 2|\mathbf{a}|^2 - 2\mathbf{a}\cdot\mathbf{c} + 2|\mathbf{c}|^2$$

**Сравниваем:**

$$\frac{3}{4}(AB^2 + BC^2 + AC^2) = \frac{3}{4}(2|\mathbf{a}|^2 - 2\mathbf{a}\cdot\mathbf{c} + 2|\mathbf{c}|^2) = \frac{3}{2}|\mathbf{a}|^2 - \frac{3}{2}\mathbf{a}\cdot\mathbf{c} + \frac{3}{2}|\mathbf{c}|^2$$

Это совпадает с суммой квадратов медиан. $\blacksquare$
