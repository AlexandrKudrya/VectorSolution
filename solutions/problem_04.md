# Задача 4

## Условие

Отрезки $AB$ и $CD$ пересекаются в точке $P$, причём $AP:PB = 2:1$, $CP = DP$. Выразите векторы $\vec{AD}$, $\vec{DB}$, $\vec{BC}$, $\vec{CA}$ через векторы $\mathbf{a} = \vec{AB}$ и $\mathbf{b} = \vec{CD}$.

## Решение

**Находим положение точки $P$.**

$AP:PB = 2:1$, значит $\vec{AP} = \frac{2}{3}\vec{AB} = \frac{2}{3}\mathbf{a}$.

$CP = DP$, значит $P$ — середина $CD$, то есть $\vec{CP} = \frac{1}{2}\vec{CD} = \frac{1}{2}\mathbf{b}$.

**Находим радиус-векторы точек** (выберем начало в точке $A$):

- $A = \vec{0}$
- $B = \mathbf{a}$
- $P = \frac{2}{3}\mathbf{a}$
- $C$: из $\vec{CP} = \frac{1}{2}\mathbf{b}$ следует $P = C + \frac{1}{2}\mathbf{b}$, откуда $C = P - \frac{1}{2}\mathbf{b} = \frac{2}{3}\mathbf{a} - \frac{1}{2}\mathbf{b}$
- $D = C + \mathbf{b} = \frac{2}{3}\mathbf{a} + \frac{1}{2}\mathbf{b}$

**Вычисляем искомые векторы:**

$$\vec{AD} = D - A = \frac{2}{3}\mathbf{a} + \frac{1}{2}\mathbf{b}$$

$$\vec{DB} = B - D = \mathbf{a} - \frac{2}{3}\mathbf{a} - \frac{1}{2}\mathbf{b} = \frac{1}{3}\mathbf{a} - \frac{1}{2}\mathbf{b}$$

$$\vec{BC} = C - B = \frac{2}{3}\mathbf{a} - \frac{1}{2}\mathbf{b} - \mathbf{a} = -\frac{1}{3}\mathbf{a} - \frac{1}{2}\mathbf{b}$$

$$\vec{CA} = A - C = -\frac{2}{3}\mathbf{a} + \frac{1}{2}\mathbf{b}$$

**Проверка:** $\vec{AD} + \vec{DB} = \frac{2}{3}\mathbf{a} + \frac{1}{2}\mathbf{b} + \frac{1}{3}\mathbf{a} - \frac{1}{2}\mathbf{b} = \mathbf{a} = \vec{AB}$ ✓

## Ответ

$$\vec{AD} = \frac{2}{3}\mathbf{a} + \frac{1}{2}\mathbf{b}, \quad \vec{DB} = \frac{1}{3}\mathbf{a} - \frac{1}{2}\mathbf{b}$$

$$\vec{BC} = -\frac{1}{3}\mathbf{a} - \frac{1}{2}\mathbf{b}, \quad \vec{CA} = -\frac{2}{3}\mathbf{a} + \frac{1}{2}\mathbf{b}$$
