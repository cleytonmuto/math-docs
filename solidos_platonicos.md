# Teorema

Existem **somente 5 sólidos platônicos**.

# Demonstração

Para um sólido platônico, definimos:

- (V) = número de vértices
- (A) = número de arestas
- (F) = número de faces

e vale a fórmula de Euler:

V - A + F = 2

Além disso, seja:

- (p) = número de lados de cada face
- (q) = número de faces que se encontram em cada vértice

Como o sólido é regular, (p) e (q) são fixos. ([Wikipedia][1])

---

# 1) Relação entre faces e arestas

Cada face tem (p) arestas.

Se contarmos as arestas por todas as faces, obteríamos (pF).

Mas cada aresta pertence a **duas faces**, então foi contada duas vezes.

Logo:

[
pF=2A
]

ou

[
F=\frac{2A}{p}
]

([Wikipedia][1])

---

# 2) Relação entre vértices e arestas

Em cada vértice encontram-se (q) arestas.

Contando pelas extremidades das arestas, temos (qV).

Cada aresta tem **duas extremidades**, então:

[
qV=2A
]

ou

[
V=\frac{2A}{q}
]

([Wikipedia][1])

---

# 3) Substituindo em Euler

Substituímos na fórmula

[
V-A+F=2
]

[
\frac{2A}{q}-A+\frac{2A}{p}=2
]

colocando (A) em evidência:

[
A\left(\frac{2}{q}-1+\frac{2}{p}\right)=2
]

dividindo por (2A):

[
\frac{1}{q}+\frac{1}{p}-\frac{1}{2}=\frac{1}{A}
]

ou

[
\frac{1}{p}+\frac{1}{q}=\frac{1}{2}+\frac{1}{A}
]

Como (A>0), então

[
\frac{1}{A}>0
]

logo

[
\frac{1}{p}+\frac{1}{q}>\frac{1}{2}
]

Essa é a desigualdade fundamental. ([Wikipedia][1])

---

# 4) Restrições sobre (p) e (q)

Como cada face tem pelo menos 3 lados e em cada vértice se encontram pelo menos 3 faces:

[
p\ge 3,\quad q\ge 3
]

Agora vamos testar os valores inteiros possíveis.

---

## Caso (p=3)

[
\frac{1}{3}+\frac{1}{q}>\frac{1}{2}
]

[
\frac{1}{q}>\frac{1}{6}
]

[
q<6
]

Como (q\ge3), temos:

[
q=3,4,5
]

Dão 3 sólidos:

- ((3,3)) tetraedro
- ((3,4)) octaedro
- ((3,5)) icosaedro

---

## Caso (p=4)

[
\frac{1}{4}+\frac{1}{q}>\frac{1}{2}
]

[
\frac{1}{q}>\frac{1}{4}
]

[
q<4
]

Então:

[
q=3
]

Dá 1 sólido:

- ((4,3)) cubo

---

## Caso (p=5)

[
\frac{1}{5}+\frac{1}{q}>\frac{1}{2}
]

[
\frac{1}{q}>\frac{3}{10}
]

[
q<\frac{10}{3}
]

Logo:

[
q=3
]

Dá 1 sólido:

- ((5,3)) dodecaedro

---

## Caso (p\ge 6)

[
\frac{1}{p}\le \frac{1}{6}
]

e como (q\ge 3),

[
\frac{1}{q}\le \frac{1}{3}
]

então

[
\frac{1}{p}+\frac{1}{q}\le \frac{1}{6}+\frac{1}{3}
==================================================

\frac{1}{2}
]

o que contradiz

[
\frac{1}{p}+\frac{1}{q}>\frac{1}{2}
]

Portanto é impossível.

([faculty.etsu.edu][2])

---

# Conclusão

As únicas possibilidades são:

[
(3,3),(3,4),(3,5),(4,3),(5,3)
]

ou seja, **exatamente 5 sólidos platônicos**:

- tetraedro
- cubo
- octaedro
- dodecaedro
- icosaedro

[
\boxed{5}
]

---

Essa prova é linda porque usa apenas **contagem + fórmula de Euler + desigualdade**.

Se quiser, posso mostrar como essa prova se conecta com a **notação de Schläfli ({p,q})**.

[1]: https://en.wikipedia.org/wiki/Platonic_solid?utm_source=chatgpt.com 'Platonic solid'

[2]: https://faculty.etsu.edu/gardnerr/5025/platonic/platonic.htm?utm_source=chatgpt.com "Foundations and Structure of Mathematics 1 \"The Platonic Solids\" webpage"
