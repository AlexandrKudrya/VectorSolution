# Задача 9*

## Условие

В квадрате $ABCD$ на сторонах $AB$ и $BC$ построены точки $K$ и $L$ соответственно, причём $BK = BL$. Отрезок $BH$ — высота в треугольнике $KBC$. Докажите, что $\angle DHL = 90°$.

## Решение

Введём систему координат с началом в точке $B$. Пусть $\vec{BA}$ направлен по оси $x$, $\vec{BC}$ — по оси $y$. Сторона квадрата равна $1$.

Координаты вершин:

$$B = (0,0), \quad A = (1,0), \quad C = (0,1), \quad D = (1,1)$$

**Координаты точек $K$ и $L$:**

$K$ на $AB$: $K = (t, 0)$ для некоторого $t \in (0,1]$.

$BK = BL = t$, $L$ на $BC$: $L = (0, t)$.

**Находим высоту $BH$ в $\triangle KBC$.**

$BH \perp KC$. Найдём точку $H$ — основание высоты из $B$ на $KC$.

$$\vec{KC} = C - K = (-t, 1)$$

Параметрическое уравнение прямой $KC$: $(t - ts,\, s)$ при $s \in \mathbb{R}$.

Точка $H$ на прямой $KC$: $H = (t - ts,\, s)$, и $\vec{BH} \perp \vec{KC}$:

$$\vec{BH} \cdot \vec{KC} = (t-ts)(-t) + s \cdot 1 = -t^2 + t^2s + s = 0$$

$$s(t^2 + 1) = t^2 \quad \Rightarrow \quad s = \frac{t^2}{t^2+1}$$

$$H = \left(\frac{t}{t^2+1},\, \frac{t^2}{t^2+1}\right)$$

**Вычисляем векторы $\vec{HD}$ и $\vec{HL}$:**

$$\vec{HD} = D - H = \left(1 - \frac{t}{t^2+1},\, 1 - \frac{t^2}{t^2+1}\right) = \left(\frac{t^2-t+1}{t^2+1},\, \frac{1}{t^2+1}\right)$$

$$\vec{HL} = L - H = \left(-\frac{t}{t^2+1},\, t - \frac{t^2}{t^2+1}\right) = \left(-\frac{t}{t^2+1},\, \frac{t^3+t-t^2}{t^2+1}\right) = \left(-\frac{t}{t^2+1},\, \frac{t(t^2-t+1)}{t^2+1}\right)$$

**Проверяем перпендикулярность:**

$$\vec{HD} \cdot \vec{HL} = \frac{t^2-t+1}{t^2+1} \cdot \left(-\frac{t}{t^2+1}\right) + \frac{1}{t^2+1} \cdot \frac{t(t^2-t+1)}{t^2+1}$$

$$= \frac{t(t^2-t+1)}{(t^2+1)^2}\left(-1 + 1\right) = 0$$

Скалярное произведение $\vec{HD} \cdot \vec{HL} = 0$ при любом $t > 0$, следовательно $DH \perp HL$, то есть $\angle DHL = 90°$. $\blacksquare$
