# Задача 8

## Условие

В треугольнике $ABC$ медианы $AM$ и $CN$ пересекаются в точке $P$. Известно, что $AM = 6$, $CN = 9$, $\angle APC = 120°$. Найдите косинус угла $ABC$.

## Решение

Медианы пересекаются в центроиде $P$, который делит каждую медиану в отношении $2:1$ от вершины.

$$AP = \frac{2}{3} \cdot 6 = 4, \quad PM = \frac{1}{3} \cdot 6 = 2$$

$$CP = \frac{2}{3} \cdot 9 = 6, \quad PN = \frac{1}{3} \cdot 9 = 3$$

**Введём векторы.** Пусть $B$ — начало координат, $\vec{BA} = \mathbf{a}$, $\vec{BC} = \mathbf{c}$.

$M$ — середина $BC$: $M = \frac{\mathbf{c}}{2}$, $N$ — середина $AB$: $N = \frac{\mathbf{a}}{2}$.

Центроид: $P = \frac{\mathbf{a} + \mathbf{c}}{3}$.

**Вычисляем:**

$$\vec{AP} = P - A = \frac{\mathbf{a}+\mathbf{c}}{3} - \mathbf{a} = -\frac{2}{3}\mathbf{a} + \frac{1}{3}\mathbf{c}$$

$$\vec{CP} = P - C = \frac{\mathbf{a}+\mathbf{c}}{3} - \mathbf{c} = \frac{1}{3}\mathbf{a} - \frac{2}{3}\mathbf{c}$$

**Составляем систему уравнений:**

$$|AP|^2 = \frac{4|\mathbf{a}|^2 - 4\mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2}{9} = 16 \quad \Rightarrow \quad 4|\mathbf{a}|^2 - 4\mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2 = 144 \quad (1)$$

$$|CP|^2 = \frac{|\mathbf{a}|^2 - 4\mathbf{a}\cdot\mathbf{c} + 4|\mathbf{c}|^2}{9} = 36 \quad \Rightarrow \quad |\mathbf{a}|^2 - 4\mathbf{a}\cdot\mathbf{c} + 4|\mathbf{c}|^2 = 324 \quad (2)$$

$$\vec{AP}\cdot\vec{CP} = |AP|\cdot|CP|\cos 120° = 4 \cdot 6 \cdot \left(-\frac{1}{2}\right) = -12$$

$$\vec{AP}\cdot\vec{CP} = \frac{-2|\mathbf{a}|^2 + 5\mathbf{a}\cdot\mathbf{c} - 2|\mathbf{c}|^2}{9} = -12$$

$$\Rightarrow \quad -2|\mathbf{a}|^2 + 5\mathbf{a}\cdot\mathbf{c} - 2|\mathbf{c}|^2 = -108 \quad (3)$$

**Решаем систему.**

$(1) - (2)$: $3|\mathbf{a}|^2 - 3|\mathbf{c}|^2 = -180$, откуда $|\mathbf{a}|^2 = |\mathbf{c}|^2 - 60$.

Подставляем в $(1)$:

$$4(|\mathbf{c}|^2 - 60) - 4\mathbf{a}\cdot\mathbf{c} + |\mathbf{c}|^2 = 144$$

$$5|\mathbf{c}|^2 - 4\mathbf{a}\cdot\mathbf{c} = 384 \quad (4)$$

Подставляем в $(3)$:

$$-2(|\mathbf{c}|^2 - 60) + 5\mathbf{a}\cdot\mathbf{c} - 2|\mathbf{c}|^2 = -108$$

$$5\mathbf{a}\cdot\mathbf{c} = 4|\mathbf{c}|^2 - 228 \quad \Rightarrow \quad \mathbf{a}\cdot\mathbf{c} = \frac{4|\mathbf{c}|^2 - 228}{5} \quad (5)$$

Подставляем $(5)$ в $(4)$:

$$5|\mathbf{c}|^2 - 4 \cdot \frac{4|\mathbf{c}|^2 - 228}{5} = 384$$

$$\frac{25|\mathbf{c}|^2 - 16|\mathbf{c}|^2 + 912}{5} = 384$$

$$9|\mathbf{c}|^2 + 912 = 1920$$

$$|\mathbf{c}|^2 = 112$$

Тогда: $|\mathbf{a}|^2 = 52$, $\mathbf{a}\cdot\mathbf{c} = \frac{4 \cdot 112 - 228}{5} = \frac{220}{5} = 44$.

**Находим $\cos \angle ABC$:**

$$\cos \angle ABC = \frac{\vec{BA}\cdot\vec{BC}}{|\vec{BA}||\vec{BC}|} = \frac{\mathbf{a}\cdot\mathbf{c}}{|\mathbf{a}||\mathbf{c}|} = \frac{44}{\sqrt{52}\cdot\sqrt{112}}$$

$$\sqrt{52 \cdot 112} = \sqrt{5824} = \sqrt{16 \cdot 364} = 4\sqrt{364} = 4 \cdot 2\sqrt{91} = 8\sqrt{91}$$

$$\cos \angle ABC = \frac{44}{8\sqrt{91}} = \frac{11}{2\sqrt{91}} = \frac{11\sqrt{91}}{182}$$

## Ответ

$$\cos \angle ABC = \frac{11\sqrt{91}}{182}$$
