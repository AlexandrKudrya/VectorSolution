# Задача 2*

## Условие

В четырёхугольнике $ABCD$ точки $M, N, K, L$ — середины сторон $AB, BC, CD, AD$ соответственно. Найдите сумму всех векторов, у которых начало — в одной из точек $A, B, C, D$, а конец — в одной из точек $M, N, K, L$.

## Решение

Нужно найти сумму 16 векторов:

$$S = \sum_{X \in \{A,B,C,D\}} \sum_{P \in \{M,N,K,L\}} \vec{XP}$$

Перегруппируем по конечным точкам:

$$S = \sum_{P \in \{M,N,K,L\}} \left(\vec{AP} + \vec{BP} + \vec{CP} + \vec{DP}\right)$$

**Используем результат задачи 1.** Пусть $O$ — точка пересечения $MK$ и $LN$. Тогда $\vec{OA} + \vec{OB} + \vec{OC} + \vec{OD} = \vec{0}$, то есть $O$ — «центроид» точек $A, B, C, D$.

Для любой точки $P$:

$$\vec{AP} + \vec{BP} + \vec{CP} + \vec{DP} = 4\vec{OP} - (\vec{OA} + \vec{OB} + \vec{OC} + \vec{OD}) + \ldots$$

Проще воспользоваться координатами. Введём начало в точке $O$, тогда $\vec{OA} + \vec{OB} + \vec{OC} + \vec{OD} = \vec{0}$, т.е. $\mathbf{a} + \mathbf{b} + \mathbf{c} + \mathbf{d} = \vec{0}$, где буквами обозначены радиус-векторы вершин.

Радиус-векторы середин:

$$\mathbf{m} = \frac{\mathbf{a}+\mathbf{b}}{2}, \quad \mathbf{n} = \frac{\mathbf{b}+\mathbf{c}}{2}, \quad \mathbf{k} = \frac{\mathbf{c}+\mathbf{d}}{2}, \quad \mathbf{l} = \frac{\mathbf{a}+\mathbf{d}}{2}$$

Сумма:

$$\mathbf{m} + \mathbf{n} + \mathbf{k} + \mathbf{l} = \frac{2(\mathbf{a}+\mathbf{b}+\mathbf{c}+\mathbf{d})}{2} = \mathbf{a}+\mathbf{b}+\mathbf{c}+\mathbf{d} = \vec{0}$$

Теперь:

$$S = \sum_{P \in \{M,N,K,L\}} \left(\vec{AP} + \vec{BP} + \vec{CP} + \vec{DP}\right)$$

Для конкретной точки $P$ с радиус-вектором $\mathbf{p}$:

$$\vec{AP} + \vec{BP} + \vec{CP} + \vec{DP} = (\mathbf{p}-\mathbf{a}) + (\mathbf{p}-\mathbf{b}) + (\mathbf{p}-\mathbf{c}) + (\mathbf{p}-\mathbf{d}) = 4\mathbf{p} - (\mathbf{a}+\mathbf{b}+\mathbf{c}+\mathbf{d}) = 4\mathbf{p}$$

Следовательно:

$$S = 4(\mathbf{m}+\mathbf{n}+\mathbf{k}+\mathbf{l}) = 4 \cdot \vec{0} = \vec{0}$$

## Ответ

$$S = \vec{0}$$
