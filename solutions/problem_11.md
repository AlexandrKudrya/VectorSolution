# Задача 11

## Условие

В треугольнике $ABC$ проведена медиана $AM$. Точки $P$ на отрезке $AM$ и $Q$ на стороне $AC$ выбраны так, что $AP:PM = 1:2$, $AQ:QC = 1:4$. Докажите, что точки $B$, $P$, $Q$ лежат на одной прямой.

## Решение

Пусть $A$ — начало координат, $\vec{AB} = \mathbf{b}$, $\vec{AC} = \mathbf{c}$.

**Координаты точек:**

- $M$ — середина $BC$: $M = \frac{\mathbf{b}+\mathbf{c}}{2}$

- $P$ на $AM$ с $AP:PM = 1:2$: $P = A + \frac{1}{3}\vec{AM} = \frac{\mathbf{b}+\mathbf{c}}{6}$

- $Q$ на $AC$ с $AQ:QC = 1:4$: $Q = \frac{1}{5}\mathbf{c}$

**Проверяем коллинеарность $B$, $P$, $Q$.**

$$\vec{BP} = P - B = \frac{\mathbf{b}+\mathbf{c}}{6} - \mathbf{b} = -\frac{5}{6}\mathbf{b} + \frac{1}{6}\mathbf{c}$$

$$\vec{BQ} = Q - B = \frac{1}{5}\mathbf{c} - \mathbf{b} = -\mathbf{b} + \frac{1}{5}\mathbf{c}$$

Проверим, является ли $\vec{BP}$ кратным $\vec{BQ}$:

Если $\vec{BP} = k \cdot \vec{BQ}$, то:

$$-\frac{5}{6} = -k \quad \Rightarrow \quad k = \frac{5}{6}$$

$$\frac{1}{6} = \frac{k}{5} = \frac{5/6}{5} = \frac{1}{6} \quad ✓$$

Значит, $\vec{BP} = \frac{5}{6}\vec{BQ}$, то есть точки $B$, $P$, $Q$ лежат на одной прямой. $\blacksquare$
