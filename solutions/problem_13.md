# Задача 13

## Условие

Пусть $A_1A_2A_3A_4A_5A_6$ — произвольный шестиугольник, и $B_1, B_2, B_3, B_4, B_5, B_6$ — середины его сторон (в порядке их следования). Докажите, что точки пересечения медиан треугольников $B_1B_3B_5$ и $B_2B_4B_6$ совпадают.

## Решение

Пусть $\mathbf{a}_i$ — радиус-вектор точки $A_i$ ($i = 1, \ldots, 6$).

**Середины сторон:**

$$B_1 = \frac{\mathbf{a}_1 + \mathbf{a}_2}{2}, \quad B_2 = \frac{\mathbf{a}_2 + \mathbf{a}_3}{2}, \quad B_3 = \frac{\mathbf{a}_3 + \mathbf{a}_4}{2}$$

$$B_4 = \frac{\mathbf{a}_4 + \mathbf{a}_5}{2}, \quad B_5 = \frac{\mathbf{a}_5 + \mathbf{a}_6}{2}, \quad B_6 = \frac{\mathbf{a}_6 + \mathbf{a}_1}{2}$$

**Центроид (точка пересечения медиан) треугольника $B_1B_3B_5$:**

$$G_1 = \frac{B_1 + B_3 + B_5}{3} = \frac{1}{3} \cdot \frac{(\mathbf{a}_1+\mathbf{a}_2) + (\mathbf{a}_3+\mathbf{a}_4) + (\mathbf{a}_5+\mathbf{a}_6)}{2}$$

$$= \frac{\mathbf{a}_1 + \mathbf{a}_2 + \mathbf{a}_3 + \mathbf{a}_4 + \mathbf{a}_5 + \mathbf{a}_6}{6}$$

**Центроид треугольника $B_2B_4B_6$:**

$$G_2 = \frac{B_2 + B_4 + B_6}{3} = \frac{1}{3} \cdot \frac{(\mathbf{a}_2+\mathbf{a}_3) + (\mathbf{a}_4+\mathbf{a}_5) + (\mathbf{a}_6+\mathbf{a}_1)}{2}$$

$$= \frac{\mathbf{a}_1 + \mathbf{a}_2 + \mathbf{a}_3 + \mathbf{a}_4 + \mathbf{a}_5 + \mathbf{a}_6}{6}$$

Получаем $G_1 = G_2$, то есть центроиды обоих треугольников совпадают. $\blacksquare$
