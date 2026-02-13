# Задача 12

## Условие

В треугольнике $ABC$ точки $M$ и $N$ расположены на сторонах $AB$ и $BC$ соответственно так, что $AM:MB = BN:NC = 1:3$. Прямые $MN$ и $AC$ пересекаются в точке $K$. Найдите отношение $AK:CK$.

## Решение

Пусть $B$ — начало координат, $\vec{BA} = \mathbf{a}$, $\vec{BC} = \mathbf{c}$.

**Координаты точек:**

- $M$ на $AB$ с $AM:MB = 1:3$. Тогда $BM:BA = 3:4$... Нет, $AM:MB = 1:3$ означает, что $M$ делит $AB$ так, что от $A$ до $M$ — четверть, от $M$ до $B$ — три четверти. Значит $M = A + \frac{1}{4}\vec{AB} = \mathbf{a} + \frac{1}{4}(-\mathbf{a}) = \frac{3}{4}\mathbf{a}$.

- $N$ на $BC$ с $BN:NC = 1:3$: $N = \frac{1}{4}\mathbf{c}$.

**Параметрическое уравнение прямой $MN$:**

Точки на прямой $MN$: $M + t(\vec{MN}) = \frac{3}{4}\mathbf{a} + t\left(\frac{1}{4}\mathbf{c} - \frac{3}{4}\mathbf{a}\right) = \frac{3}{4}(1-t)\mathbf{a} + \frac{t}{4}\mathbf{c}$

**Параметрическое уравнение прямой $AC$:**

Точки на прямой $AC$: $A + s\vec{AC} = \mathbf{a} + s(\mathbf{c} - \mathbf{a}) = (1-s)\mathbf{a} + s\mathbf{c}$

**Находим пересечение.** Приравниваем коэффициенты при $\mathbf{a}$ и $\mathbf{c}$:

При $\mathbf{c}$: $\frac{t}{4} = s$

При $\mathbf{a}$: $\frac{3}{4}(1-t) = 1-s$

Из первого: $s = \frac{t}{4}$. Подставляем во второе:

$$\frac{3}{4}(1-t) = 1 - \frac{t}{4}$$

$$\frac{3}{4} - \frac{3t}{4} = 1 - \frac{t}{4}$$

$$-\frac{3t}{4} + \frac{t}{4} = 1 - \frac{3}{4}$$

$$-\frac{t}{2} = \frac{1}{4} \quad \Rightarrow \quad t = -\frac{1}{2}$$

$$s = \frac{-1/2}{4} = -\frac{1}{8}$$

**Точка $K$:**

$$K = (1-s)\mathbf{a} + s\mathbf{c} = \frac{9}{8}\mathbf{a} - \frac{1}{8}\mathbf{c}$$

Параметр $s = -\frac{1}{8}$ означает, что $K$ лежит на прямой $AC$, но вне отрезка $AC$ (за точкой $A$).

**Вычисляем отношение:**

$$\vec{AK} = K - A = \frac{9}{8}\mathbf{a} - \frac{1}{8}\mathbf{c} - \mathbf{a} = \frac{1}{8}(\mathbf{a} - \mathbf{c})$$

$$\vec{CK} = K - C = \frac{9}{8}\mathbf{a} - \frac{1}{8}\mathbf{c} - \mathbf{c} = \frac{9}{8}\mathbf{a} - \frac{9}{8}\mathbf{c} = \frac{9}{8}(\mathbf{a} - \mathbf{c})$$

Оба вектора сонаправлены (множитель $(\mathbf{a}-\mathbf{c})$ одинаков), поэтому:

$$\frac{AK}{CK} = \frac{1/8}{9/8} = \frac{1}{9}$$

## Ответ

$$AK : CK = 1 : 9$$
