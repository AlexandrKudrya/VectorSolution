# Задача 5*

## Условие

В трапеции $ABCD$ отношение оснований $AD$ и $BC$ равно $4:3$. Выразите векторы $\vec{AC}$, $\vec{BC}$, $\vec{BD}$, $\vec{DA}$ через векторы $\mathbf{a} = \vec{AB}$ и $\mathbf{b} = \vec{DC}$.

## Решение

В трапеции $ABCD$ основания $AD \parallel BC$, причём $AD:BC = 4:3$.

**Шаг 1.** Связь замкнутого контура:

$$\vec{AB} + \vec{BC} + \vec{CD} + \vec{DA} = \vec{0}$$

$$\mathbf{a} + \vec{BC} - \mathbf{b} + \vec{DA} = \vec{0}$$

$$\vec{BC} = \mathbf{b} - \mathbf{a} - \vec{DA} = \mathbf{b} - \mathbf{a} + \vec{AD}$$

**Шаг 2.** Используем условие параллельности и соотношение длин.

$AD \parallel BC$ и $|AD|:|BC| = 4:3$. Так как $AD$ и $BC$ — основания трапеции (при обходе $A \to B \to C \to D$ они направлены в противоположные стороны):

$$\vec{BC} = -\frac{3}{4}\vec{AD}$$

Подставляя в уравнение контура:

$$-\frac{3}{4}\vec{AD} = \mathbf{b} - \mathbf{a} + \vec{AD}$$

$$-\frac{7}{4}\vec{AD} = \mathbf{b} - \mathbf{a}$$

$$\vec{AD} = \frac{4}{7}(\mathbf{a} - \mathbf{b})$$

**Шаг 3.** Вычисляем все искомые векторы:

$$\vec{BC} = -\frac{3}{4} \cdot \frac{4}{7}(\mathbf{a} - \mathbf{b}) = -\frac{3}{7}\mathbf{a} + \frac{3}{7}\mathbf{b}$$

$$\vec{AC} = \vec{AB} + \vec{BC} = \mathbf{a} - \frac{3}{7}\mathbf{a} + \frac{3}{7}\mathbf{b} = \frac{4}{7}\mathbf{a} + \frac{3}{7}\mathbf{b}$$

$$\vec{BD} = \vec{BA} + \vec{AD} = -\mathbf{a} + \frac{4}{7}(\mathbf{a} - \mathbf{b}) = -\frac{3}{7}\mathbf{a} - \frac{4}{7}\mathbf{b}$$

$$\vec{DA} = -\vec{AD} = -\frac{4}{7}\mathbf{a} + \frac{4}{7}\mathbf{b}$$

**Проверка:** $\vec{AC} = \vec{AD} + \vec{DC} = \frac{4}{7}(\mathbf{a}-\mathbf{b}) + \mathbf{b} = \frac{4}{7}\mathbf{a} + \frac{3}{7}\mathbf{b}$ ✓

## Ответ

$$\vec{AC} = \frac{4}{7}\mathbf{a} + \frac{3}{7}\mathbf{b}, \quad \vec{BC} = -\frac{3}{7}\mathbf{a} + \frac{3}{7}\mathbf{b}$$

$$\vec{BD} = -\frac{3}{7}\mathbf{a} - \frac{4}{7}\mathbf{b}, \quad \vec{DA} = -\frac{4}{7}\mathbf{a} + \frac{4}{7}\mathbf{b}$$
