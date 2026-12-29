---
title: "Aula 14 · Séries numéricas (Parte 2)"
number: "14"
summary: "Séries de termos positivos, a proposição que limita sua convergência e os testes da integral, da comparação, da razão, da raiz e das séries alternadas, com a série-p como referência e todos os exemplos resolvidos."
status: "available"
eyebrow: "cálculo ii · slides da aula"
lede: "Nesta aula você aprende a decidir se uma série converge ou diverge, escolhendo o teste certo para cada caso e conferindo cada passo com calma."
---

## 1. Séries de termos positivos {#termos-positivos}

Vamos trabalhar nesta aula com séries $\displaystyle\sum_{k=1}^{\infty} a_k$ em que cada $a_k > 0$, qualquer que seja $k \in \mathbb{N}$. Essas séries são denominadas **séries de termos positivos**.

:::formula[Série de termos positivos]
$$
\sum_{k=1}^{\infty} a_k \qquad \text{com} \qquad a_k > 0 \ \text{ para todo } k \in \mathbb{N}
$$
:::

Antes de apresentar os testes de convergência, vamos demonstrar um resultado sobre a **limitação** de séries de termos positivos. Ele nos permite concluir sobre convergência ou divergência apenas olhando para as somas parciais.

### Proposição: limitação das somas parciais {#limitacao}

:::formula[Proposição (limitação)]
Se $\displaystyle\sum_{k=1}^{\infty} a_k$ é uma série de termos positivos e existe $M \in \mathbb{R}$ tal que

$$
S_n = a_1 + a_2 + \cdots + a_n \le M,
$$

qualquer que seja $n \in \mathbb{N}$, então a série converge para $S \le M$. Caso contrário, a série é divergente.
:::

**Demonstração.** Como a série tem termos positivos, cada soma parcial é maior que a anterior, pois $S_{n+1} = S_n + a_{n+1}$ com $a_{n+1} > 0$. Assim,

$$
S_1 < S_2 < \cdots < S_n < \cdots
$$

e a sequência $(S_n)$ é crescente. Então:

1. **Se existe $M$ tal que $S_n \le M$ para todo $n$:** a sequência é crescente e limitada, logo é convergente. Assim, $S = \lim_{n\to\infty} S_n$ existe e satisfaz $S \le M$.
2. **Caso contrário:** a sequência é crescente e ilimitada, logo é divergente. Com maior razão, a série também diverge.

:::result
Para séries de termos positivos, basta controlar as somas parciais: se elas ficam abaixo de uma constante, a série converge; se não ficam, ela diverge.
:::

## 2. Série-p {#serie-p}

:::formula[Definição (série-p)]
Uma **série-p** é uma série do tipo

$$
\sum_{k=1}^{\infty} \frac{1}{k^p} = 1 + \frac{1}{2^p} + \frac{1}{3^p} + \cdots + \frac{1}{k^p} + \cdots
$$

em que $p > 0$.
:::

:::note[Observação]
Já vimos no estudo de integrais impróprias que a série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k^p}$ é tal que:

1. converge se $p > 1$;
2. diverge se $p \le 1$.

Essa informação será usada como referência de comparação nos testes que seguem.
:::

## 3. Testes de convergência {#testes}

Os testes a seguir permitem decidir a convergência de uma série sem calcular sua soma. Cada um tem hipóteses próprias, e a escolha do teste certo é quase tão importante quanto aplicá-lo bem.

### Teste da integral {#teste-integral}

:::formula[Proposição (teste da integral)]
Suponha que $f$ seja uma função contínua, positiva e decrescente no intervalo $I = [1, +\infty)$, e tal que $f(n) = a_n$. Então, a série $\displaystyle\sum_{k=1}^{\infty} a_k$ é convergente se, e somente se, a integral imprópria $\displaystyle\int_1^{\infty} f(x)\,dx$ for convergente. Em outras palavras:

1. Se $\displaystyle\int_1^{\infty} f(x)\,dx$ converge, então a série $\displaystyle\sum_{k=1}^{\infty} a_k$ também converge;
2. Se $\displaystyle\int_1^{\infty} f(x)\,dx$ diverge, então a série $\displaystyle\sum_{k=1}^{\infty} a_k$ também diverge.
:::

::::example{n="1"}
#### Teste da integral — $\displaystyle\sum_{k=1}^{\infty}\frac{1}{k^2+1}$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty}\frac{1}{k^2+1}$ é convergente ou divergente.

1. Tomamos $f(x) = \dfrac{1}{x^2+1}$. Essa função é contínua, positiva e decrescente em $[1,+\infty)$, então o teste da integral se aplica. Vamos verificar se a integral imprópria $\displaystyle\int_1^{\infty}\frac{dx}{x^2+1}$ converge ou diverge.

2. Escrevemos a integral imprópria como limite:

   $$
   \int_1^{\infty}\frac{dx}{x^2+1} = \lim_{b\to\infty}\int_1^{b}\frac{dx}{x^2+1}
   $$

3. Uma primitiva de $\dfrac{1}{x^2+1}$ é $\arctan x$. (O slide justifica isso com a substituição $x = \tan\theta$: como $dx = \sec^2\theta\,d\theta$ e $x^2+1 = \sec^2\theta$, a integral vira $\int d\theta = \theta = \arctan x$.) Então:

   $$
   \lim_{b\to\infty}\Big[\arctan x\Big]_1^{b} = \lim_{b\to\infty}\left(\arctan b - \arctan 1\right)
   $$

4. Usando $\arctan b \to \dfrac{\pi}{2}$ quando $b\to\infty$ e $\arctan 1 = \dfrac{\pi}{4}$:

   $$
   \lim_{b\to\infty}\left(\arctan b - \arctan 1\right) = \frac{\pi}{2} - \frac{\pi}{4} = \frac{\pi}{4}
   $$

5. Como a integral $\displaystyle\int_1^{\infty}\frac{dx}{x^2+1}$ converge, pelo teste da integral a série também converge.

:::result{kind="converge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{1}{k^2+1}$ é **convergente**.
:::
::::

::::example{n="2"}
#### Teste da integral — $\displaystyle\sum_{k=1}^{\infty}\frac{\ln k}{k}$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty}\frac{\ln k}{k}$ é convergente ou divergente.

1. Pelo teste da integral, vamos verificar se a integral imprópria $\displaystyle\int_1^{\infty}\frac{\ln x}{x}\,dx$ converge ou diverge. A função $f(x) = \dfrac{\ln x}{x}$ é contínua e positiva no intervalo $I = [1,+\infty)$ (em $x = 1$ temos $\ln 1 = 0$, o que não altera a conclusão, como veremos). Mas não é imediato saber se $f$ é crescente ou decrescente nesse intervalo.

2. Investigamos o comportamento de $f$ pela derivada, usando a regra do quociente:

   $$
   f'(x) = \frac{\dfrac{1}{x}\cdot x - 1\cdot\ln x}{x^2} = \frac{1 - \ln x}{x^2}
   $$

3. Temos $f'(x) < 0$ quando $1 - \ln x < 0$, ou seja, quando $\ln x > 1$, o que equivale a $x > e$. Assim, $f$ é decrescente em $[e,+\infty)$, e podemos aplicar o teste da integral à série. (Como mudar finitamente muitos termos não altera a convergência, o fato de $f$ só decrescer a partir de $x = e$ é suficiente.)

4. Calculamos a integral:

   $$
   \int_1^{\infty}\frac{\ln x}{x}\,dx = \lim_{b\to\infty}\int_1^{b}\frac{\ln x}{x}\,dx = \lim_{b\to\infty}\left[\frac{(\ln x)^2}{2}\right]_1^{b} = \lim_{b\to\infty}\left(\frac{(\ln b)^2}{2} - \frac{(\ln 1)^2}{2}\right)
   $$

5. Como $\ln 1 = 0$, temos $\dfrac{(\ln 1)^2}{2} = 0$, e então:

   $$
   \lim_{b\to\infty}\frac{(\ln b)^2}{2} = \infty - 0 = \infty
   $$

6. A integral diverge. Logo, pelo teste da integral, a série $\displaystyle\sum_{k=1}^{\infty}\frac{\ln k}{k}$ diverge.

:::result{kind="diverge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{\ln k}{k}$ é **divergente**.
:::
::::

:::note[Cuidado com o significado do teste da integral]
Dizer que a integral $\displaystyle\int_1^{\infty} f(x)\,dx$ converge para um certo número **não** significa que a série $\displaystyle\sum_{k=1}^{\infty} a_k$ converge para o mesmo número. Por exemplo, a integral

$$
\int_1^{\infty}\frac{1}{x^2}\,dx = 1
$$

enquanto a série é tal que

$$
\sum_{k=1}^{\infty}\frac{1}{k^2} = \frac{\pi^2}{6}.
$$

O teste da integral informa apenas se a série converge ou diverge, e não qual é a sua soma.
:::

### Teste da comparação {#teste-comparacao}

:::formula[Proposição (teste da comparação)]
Sejam $\displaystyle\sum_{k=1}^{\infty} a_k$ e $\displaystyle\sum_{k=1}^{\infty} b_k$ séries de termos positivos.

1. Se $\displaystyle\sum_{k=1}^{\infty} b_k$ converge e $a_k \le b_k$ para todo $k \in \mathbb{N}$, então $\displaystyle\sum_{k=1}^{\infty} a_k$ também converge;
2. Se $\displaystyle\sum_{k=1}^{\infty} a_k$ diverge e $a_k \le b_k$ para todo $k \in \mathbb{N}$, então $\displaystyle\sum_{k=1}^{\infty} b_k$ também diverge.
:::

::::example{n="3"}
#### Teste da comparação — $\displaystyle\sum_{k=1}^{\infty}\frac{1}{2+5^k}$

**Enunciado:** determine, pelo teste da comparação, se a série $\displaystyle\sum_{k=1}^{\infty}\frac{1}{2+5^k}$ converge ou diverge.

1. A série nos sugere uma comparação com $\displaystyle\sum_{k=1}^{\infty}\frac{1}{5^k}$, pois

   $$
   \frac{1}{2+5^k} < \frac{1}{5^k}, \qquad \forall\, k \in \mathbb{N}
   $$

   Isso vale porque $2 + 5^k > 5^k > 0$.

2. A série $\displaystyle\sum_{k=1}^{\infty}\frac{1}{5^k} = \sum_{k=1}^{\infty}\left(\frac{1}{5}\right)^k$ é uma série geométrica de razão $|r| = \dfrac{1}{5} < 1$, logo converge. (Sua soma, a partir de $k = 1$, é $\dfrac{1/5}{1 - 1/5} = \dfrac{1}{4}$.)

3. Pelo teste da comparação, como $\displaystyle\sum_{k=1}^{\infty}\frac{1}{5^k}$ converge e $\dfrac{1}{2+5^k} \le \dfrac{1}{5^k}$, a série $\displaystyle\sum_{k=1}^{\infty}\frac{1}{2+5^k}$ também converge.

:::result{kind="converge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{1}{2+5^k}$ é **convergente**.
:::
::::

::::example{n="4"}
#### Teste da comparação — $\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k-1}}$

**Enunciado:** determine, pelo teste da comparação, se a série $\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k-1}}$ converge ou diverge.

1. A série nos sugere uma comparação com $\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k}}$, pois

   $$
   \frac{3}{\sqrt{k}} < \frac{3}{\sqrt{k-1}}, \qquad \forall\, k \in \mathbb{N} - \{1\}
   $$

   Isso vale porque, para $k \ge 2$, temos $0 < k-1 < k$, e portanto $\sqrt{k-1} < \sqrt{k}$.

2. A série $\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k}}$ é divergente, pois é uma série-p com $p = \dfrac{1}{2} < 1$.

3. Pelo teste da comparação (parte 2), como $\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k}}$ diverge e $\dfrac{3}{\sqrt{k}} < \dfrac{3}{\sqrt{k-1}}$, a série $\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k-1}}$ também diverge.

:::result{kind="diverge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{3}{\sqrt{k-1}}$ é **divergente**.
:::
::::

:::warn[Atenção ao primeiro termo]
No enunciado a soma começa em $k = 1$, mas no termo $k = 1$ o denominador seria $\sqrt{0} = 0$, o que não é definido. Por isso a comparação vale para $k \ge 2$, e a série efetivamente começa em $k = 2$. Isso não altera a conclusão, porque remover um número finito de termos não muda a convergência ou a divergência.
:::

### Teste da razão {#teste-razao}

:::formula[Proposição (teste da razão)]
Seja $\displaystyle\sum_{k=1}^{\infty} a_k$ uma série de termos positivos e suponha que

$$
\lim_{k\to\infty}\frac{a_{k+1}}{a_k} = L.
$$

Então:

1. Se $L < 1$, a série é convergente;
2. Se $L > 1$, ou $\displaystyle\lim_{k\to\infty}\frac{a_{k+1}}{a_k} = \infty$, a série é divergente;
3. Se $L = 1$, o teste é inconclusivo.
:::

::::example{n="5"}
#### Teste da razão — $\displaystyle\sum_{k=1}^{\infty}\frac{3^k}{k!}$

**Enunciado:** determine, pelo teste da razão, se a série $\displaystyle\sum_{k=1}^{\infty}\frac{3^k}{k!}$ converge ou diverge.

1. Temos $a_k = \dfrac{3^k}{k!}$ e $a_{k+1} = \dfrac{3^{k+1}}{(k+1)!}$.

2. Calculamos a razão e simplificamos:

   $$
   \lim_{k\to\infty}\frac{a_{k+1}}{a_k} = \lim_{k\to\infty}\frac{3^{k+1}/(k+1)!}{3^k/k!} = \lim_{k\to\infty}\frac{3^{k}\cdot 3}{(k+1)\cdot k!}\cdot\frac{k!}{3^k}
   $$

3. Fazendo as simplificações, sobra:

   $$
   \lim_{k\to\infty}\frac{a_{k+1}}{a_k} = \lim_{k\to\infty}\frac{3}{k+1} = 0 < 1
   $$

4. Logo, pelo teste da razão, a série converge.

:::result{kind="converge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{3^k}{k!}$ é **convergente**.
:::
::::

::::example{n="6"}
#### Teste da razão — $\displaystyle\sum_{k=1}^{\infty}\frac{3^k}{k^2}$

**Enunciado:** determine, pelo teste da razão, se a série $\displaystyle\sum_{k=1}^{\infty}\frac{3^k}{k^2}$ converge ou diverge.

1. Temos $a_k = \dfrac{3^k}{k^2}$ e $a_{k+1} = \dfrac{3^{k+1}}{(k+1)^2}$.

2. Calculamos a razão:

   $$
   \lim_{k\to\infty}\frac{a_{k+1}}{a_k} = \lim_{k\to\infty}\frac{3^{k+1}/(k+1)^2}{3^k/k^2} = \lim_{k\to\infty}\frac{3^{k}\cdot 3}{(k+1)^2}\cdot\frac{k^2}{3^k}
   $$

3. Fazendo as simplificações, vem:

   $$
   \lim_{k\to\infty}\frac{a_{k+1}}{a_k} = 3\lim_{k\to\infty}\left(\frac{k}{k+1}\right)^2 = 3 \cdot 1 = 3 > 1
   $$

4. Logo, pelo teste da razão, a série diverge.

:::result{kind="diverge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{3^k}{k^2}$ é **divergente**.
:::
::::

### Teste da raiz {#teste-raiz}

:::formula[Proposição (teste da raiz)]
Seja $\displaystyle\sum_{k=1}^{\infty} a_k$ uma série de termos positivos e suponha que

$$
\lim_{k\to\infty}\sqrt[k]{a_k} = L.
$$

Então:

1. Se $L < 1$, a série é convergente;
2. Se $L > 1$, ou $\displaystyle\lim_{k\to\infty}\sqrt[k]{a_k} = \infty$, a série é divergente;
3. Se $L = 1$, o teste é inconclusivo.
:::

::::example{n="7"}
#### Teste da raiz — $\displaystyle\sum_{k=1}^{\infty}\frac{2^{3k+1}}{k^k}$

**Enunciado:** determine, pelo teste da raiz, se a série $\displaystyle\sum_{k=1}^{\infty}\frac{2^{3k+1}}{k^k}$ converge ou diverge.

1. Aplicamos o teste da raiz. Como $a_k = \dfrac{2^{3k+1}}{k^k}$, temos

   $$
   \sqrt[k]{a_k} = \frac{\left(2^{3k+1}\right)^{1/k}}{k}
   $$

2. Usamos a propriedade das potências, $\left(2^{3k+1}\right)^{1/k} = 2^{(3k+1)/k} = 2^{3 + 1/k} = 8\cdot 2^{1/k}$:

   $$
   \lim_{k\to\infty}\sqrt[k]{a_k} = \lim_{k\to\infty}\frac{8\cdot 2^{1/k}}{k}
   $$

3. Aplicando o limite, como $2^{1/k} \to 1$ quando $k\to\infty$, o numerador tende a $8$ e o denominador tende a $\infty$:

   $$
   \lim_{k\to\infty}\sqrt[k]{a_k} = 0 < 1
   $$

4. Logo, pelo teste da raiz, a série converge.

:::result{kind="converge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{2^{3k+1}}{k^k}$ é **convergente**.
:::
::::

::::example{n="8"}
#### Teste da raiz — $\displaystyle\sum_{k=1}^{\infty}\frac{k^k}{10^{k+1}}$

**Enunciado:** determine, pelo teste da raiz, se a série $\displaystyle\sum_{k=1}^{\infty}\frac{k^k}{10^{k+1}}$ converge ou diverge.

1. Aplicamos o teste da raiz. Como $a_k = \dfrac{k^k}{10^{k+1}}$, temos

   $$
   \sqrt[k]{a_k} = \frac{k}{10^{(k+1)/k}} = \frac{k}{10\cdot 10^{1/k}}
   $$

2. Aplicamos o limite. Como $10^{1/k} \to 1$, o denominador tende a $10$, enquanto o numerador tende a $\infty$:

   $$
   \lim_{k\to\infty}\sqrt[k]{a_k} = \lim_{k\to\infty}\frac{k}{10\cdot 10^{1/k}} = \infty
   $$

3. Logo, pelo teste da raiz, a série diverge.

:::result{kind="diverge"}
$\displaystyle\sum_{k=1}^{\infty}\frac{k^k}{10^{k+1}}$ é **divergente**.
:::
::::

### Séries alternadas {#teste-alternadas}

:::formula[Proposição (teste para séries alternadas)]
Se a série alternada

$$
\sum_{k=1}^{\infty}(-1)^{k-1} b_k = b_1 - b_2 + b_3 - b_4 + \cdots, \qquad \text{com } b_k > 0,
$$

satisfaz:

1. $b_{k+1} \le b_k$;
2. $\displaystyle\lim_{k\to\infty} b_k = 0$.

Então, a série é convergente.
:::

::::example{n="9"}
#### Séries alternadas — série harmônica alternada

**Enunciado:** verifique se a série harmônica alternada $\displaystyle\sum_{k=1}^{\infty}(-1)^{k-1}\frac{1}{k} = 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots$ é convergente ou divergente.

1. Escrevemos $b_k = \dfrac{1}{k}$. Então $b_{k+1} = \dfrac{1}{k+1}$, e claramente $b_{k+1} < b_k$.

2. Além disso,

   $$
   \lim_{k\to\infty}\frac{1}{k} = 0
   $$

3. Como as duas condições do teste são satisfeitas, pelo teste das séries alternadas a série é convergente.

:::result{kind="converge"}
$\displaystyle\sum_{k=1}^{\infty}(-1)^{k-1}\frac{1}{k}$ é **convergente**.
:::
::::

::::example{n="10"}
#### Séries alternadas — $\displaystyle\sum_{k=1}^{\infty}(-1)^k\frac{3k}{4k-1}$

**Enunciado:** verifique se a série alternada $\displaystyle\sum_{k=1}^{\infty}(-1)^k\frac{3k}{4k-1} = -1 + \frac{6}{7} - \frac{9}{11} + \cdots$ é convergente ou divergente.

1. Calculamos o limite do termo geral em valor absoluto, $\dfrac{3k}{4k-1}$:

   $$
   \lim_{k\to\infty}\frac{3k}{4k-1} = \frac{3}{4} \neq 0
   $$

2. Como o limite não é zero, a segunda condição do teste das séries alternadas não é satisfeita, e o teste não permite concluir convergência.

3. Os termos não tendem a zero, então a série não pode convergir. Assim, a série diverge.

:::result{kind="diverge"}
$\displaystyle\sum_{k=1}^{\infty}(-1)^k\frac{3k}{4k-1}$ é **divergente**.
:::
::::

:::warn[Por que a conclusão é divergência]
O teste das séries alternadas só garante convergência quando $\lim b_k = 0$. Ele não serve para concluir divergência. Aqui o argumento correto é que, se uma série $\displaystyle\sum a_k$ converge, então $a_k \to 0$ (de fato, $a_k = S_k - S_{k-1}$, e ambas as somas parciais tendem a $S$). Como $\dfrac{3k}{4k-1} \to \dfrac{3}{4} \neq 0$, o termo geral não tende a zero e a série diverge. Esse fato não aparece nos slides; ele é o complemento necessário para fechar a conclusão.
:::

::::example{n="11"}
#### Séries alternadas — $\displaystyle\sum_{k=1}^{\infty}(-1)^k\,\mathrm{sen}\!\left(\frac{\pi}{k}\right)$

**Enunciado:** verifique se a série alternada $\displaystyle\sum_{k=1}^{\infty}(-1)^k\,\mathrm{sen}\!\left(\frac{\pi}{k}\right)$ é convergente ou divergente.

1. Escrevemos $b_k = \mathrm{sen}\!\left(\dfrac{\pi}{k}\right)$ e $b_{k+1} = \mathrm{sen}\!\left(\dfrac{\pi}{k+1}\right)$. Com exceção de $k = 1$, temos $b_{k+1} < b_k$. Para $k \ge 2$, os ângulos $\dfrac{\pi}{k}$ estão em $\left(0, \dfrac{\pi}{2}\right]$ e diminuem à medida que $k$ cresce; como o seno é crescente nesse intervalo, o seno também diminui.

2. A exceção em $k = 1$ ocorre porque $b_1 = \mathrm{sen}\,\pi = 0$, enquanto $b_2 = \mathrm{sen}\,\dfrac{\pi}{2} = 1$. Essa exceção é inofensiva, porque o teste só precisa valer a partir de algum índice em diante.

3. Calculamos o limite:

   $$
   \lim_{k\to\infty}\mathrm{sen}\!\left(\frac{\pi}{k}\right) = \mathrm{sen}\,0 = 0
   $$

4. Logo, pelo teste das séries alternadas, a série é convergente.

:::result{kind="converge"}
$\displaystyle\sum_{k=1}^{\infty}(-1)^k\,\mathrm{sen}\!\left(\frac{\pi}{k}\right)$ é **convergente**.
:::
::::

## 4. Resumo da aula {#resumo}

:::cheat
#### Série de termos positivos

$$
\sum_{k=1}^{\infty} a_k, \qquad a_k > 0
$$

#### Limitação

Se $S_n \le M$ para todo $n$, a série converge para $S \le M$. Caso contrário, diverge.

#### Série-p

$$
\sum_{k=1}^{\infty}\frac{1}{k^p}, \qquad p>0
$$

Converge se $p > 1$; diverge se $p \le 1$.

#### Teste da integral

Se $f$ é contínua, positiva e decrescente em $[1,+\infty)$ e $f(n) = a_n$, então $\sum a_k$ converge se, e somente se, $\int_1^{\infty} f(x)\,dx$ converge.

#### Teste da comparação

Se $0 \le a_k \le b_k$: $\sum b_k$ converge $\Rightarrow$ $\sum a_k$ converge; $\sum a_k$ diverge $\Rightarrow$ $\sum b_k$ diverge.

#### Teste da razão

$$
\lim_{k\to\infty}\frac{a_{k+1}}{a_k} = L
$$

$L < 1$ converge; $L > 1$ (ou $\infty$) diverge; $L = 1$ inconclusivo.

#### Teste da raiz

$$
\lim_{k\to\infty}\sqrt[k]{a_k} = L
$$

$L < 1$ converge; $L > 1$ (ou $\infty$) diverge; $L = 1$ inconclusivo.

#### Séries alternadas

$\sum (-1)^{k-1} b_k$ com $b_k > 0$ converge se $b_{k+1} \le b_k$ e $\lim b_k = 0$.

#### Cuidados

A integral e a soma da série não são o mesmo número. O teste das séries alternadas só garante convergência; para concluir divergência, use a condição do termo geral: se $\lim a_k \neq 0$, a série diverge.
:::
