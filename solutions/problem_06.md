# Задача 6

## Условие

В треугольнике $ABC$ точка $K$ на стороне $AB$ расположена так, что $AK:KB = m:n$. Выразите вектор $\vec{CK}$ через векторы $\mathbf{a} = \vec{CA}$ и $\mathbf{b} = \vec{CB}$.

## Решение

Точка $K$ делит отрезок $AB$ в отношении $AK:KB = m:n$. Значит:

$$K = A + \frac{m}{m+n}(B - A) = A + \frac{m}{m+n}\vec{AB}$$

Вычислим $\vec{CK}$:

$$\vec{CK} = K - C = (A - C) + \frac{m}{m+n}(B - A)$$

$$= \mathbf{a} + \frac{m}{m+n}(\mathbf{b} - \mathbf{a})$$

$$= \mathbf{a}\left(1 - \frac{m}{m+n}\right) + \frac{m}{m+n}\mathbf{b}$$

$$= \frac{n}{m+n}\mathbf{a} + \frac{m}{m+n}\mathbf{b}$$

## Ответ

$$\vec{CK} = \frac{n\mathbf{a} + m\mathbf{b}}{m+n}$$
