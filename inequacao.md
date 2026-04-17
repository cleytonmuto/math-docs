## Solução

**Substituição:** Seja $t = 2^x$, onde $t > 0$.

Como $4^x = (2^2)^x = (2^x)^2 = t^2$, a equação se torna:

$$
t^2 - (m-2)t + 2m + 1 = 0
$$

---

### Condição para existência de raiz real

Precisamos que essa equação em $t$ tenha **pelo menos uma raiz $t > 0$** .

**Discriminante** (condição necessária):

$$
\Delta = (m-2)^2 - 4(2m+1) \geq 0
$$

$$
m^2 - 4m + 4 - 8m - 4 \geq 0
$$

$$
m^2 - 12m \geq 0
$$

$$
m(m - 12) \geq 0
$$

$$
\boxed{m \leq 0 \text{ ou } m \geq 12}
$$

---

### Verificar que a raiz é positiva ($t > 0$)

Pelas relações de Vieta para $t^2 - (m-2)t + (2m+1) = 0$:

- **Soma das raízes:** $t_1 + t_2 = m - 2$
- **Produto das raízes:** $t_1 \cdot t_2 = 2m + 1$

**Caso 1: Duas raízes positivas**

Exige soma $> 0$ e produto $> 0$:

- $m - 2 > 0 \Rightarrow m > 2$
- $2m + 1 > 0 \Rightarrow m > -\frac{1}{2}$

Combinando com $\Delta \geq 0$: $m \geq 12$

**Caso 2: Uma raiz positiva e uma negativa**

Exige produto $< 0$:

$$
2m + 1 < 0 \Rightarrow m < -\frac{1}{2}
$$

Neste caso, $\Delta > 0$ automaticamente (raízes reais distintas de sinais opostos). Combinando com $m \leq 0$: $m < -\dfrac{1}{2}$

---

### Conclusão

Reunindo os dois casos:

$$
\boxed{m < -\dfrac{1}{2} \text{ ou } m \geq 12}
$$
