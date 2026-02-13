# Задача 3

## Условие

В треугольнике $ABC$ точка $M$ на стороне $AB$, точка $N$ на стороне $BC$ и точки $K$ и $L$ на стороне $AC$ выбраны так, что $AM:AB = 2:3$, $CN = NB$, $AK:AC = 2:5$, $CL:AC = 1:5$.

Докажите, что отрезки $MK$ и $NL$ параллельны, и выразите вектор $\vec{KM}$ через вектор $\vec{LN}$.

## Решение

Введём начало координат в точке $A$. Обозначим $\vec{AB} = \mathbf{b}$, $\vec{AC} = \mathbf{c}$.

**Находим координаты точек:**

- $M$: $AM:AB = 2:3$, значит $\vec{AM} = \frac{2}{3}\mathbf{b}$, то есть $M = \frac{2}{3}\mathbf{b}$.

- $N$: $CN = NB$ — значит $N$ — середина $BC$. $N = \frac{\mathbf{b}+\mathbf{c}}{2}$.

- $K$: $AK:AC = 2:5$, значит $K = \frac{2}{5}\mathbf{c}$.

- $L$: $CL:AC = 1:5$. Вектор $\vec{CL}$ направлен от $C$ к $A$ и имеет длину $\frac{1}{5}|AC|$. Значит $L = C + \frac{1}{5}(A - C) = \mathbf{c} - \frac{1}{5}\mathbf{c} = \frac{4}{5}\mathbf{c}$.

**Вычисляем векторы:**

$$\vec{KM} = M - K = \frac{2}{3}\mathbf{b} - \frac{2}{5}\mathbf{c}$$

$$\vec{LN} = N - L = \frac{\mathbf{b}+\mathbf{c}}{2} - \frac{4}{5}\mathbf{c} = \frac{1}{2}\mathbf{b} - \frac{3}{10}\mathbf{c}$$

Приведём к общему виду:

$$\vec{KM} = \frac{2}{3}\mathbf{b} - \frac{2}{5}\mathbf{c} = \frac{2}{15}(5\mathbf{b} - 3\mathbf{c})$$

$$\vec{LN} = \frac{1}{2}\mathbf{b} - \frac{3}{10}\mathbf{c} = \frac{1}{10}(5\mathbf{b} - 3\mathbf{c})$$

**Параллельность:**

$$\vec{KM} = \frac{2/15}{1/10} \cdot \vec{LN} = \frac{4}{3} \cdot \vec{LN}$$

Векторы $\vec{KM}$ и $\vec{LN}$ коллинеарны, следовательно $MK \parallel NL$. $\blacksquare$

## Ответ

$$\vec{KM} = \frac{4}{3}\vec{LN}$$
