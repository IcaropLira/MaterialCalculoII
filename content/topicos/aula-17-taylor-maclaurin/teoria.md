---
title: "Aula 17 · Séries de Funções (Parte 2)"
number: "17"
summary: "Derivação termo a termo de séries de potências, as séries de Taylor e de Maclaurin, oito exemplos de Maclaurin (incluindo π via arctan), a equação e a identidade de Euler."
status: "available"
eyebrow: "cálculo ii · slides da aula"
lede: "Toda função suave pode, sob as condições certas, ser escrita como uma soma infinita de potências; esta aula ensina como encontrar essa soma e por que ela funciona."
---

## 1. Séries de potências e suas derivadas {#potencias kicker="ponto de partida" toc="Séries de potências e derivadas"}

A aula anterior estudou as **séries de potências**. Uma série de potências escrita na forma

$$
f(x) = \sum_{k=0}^{\infty} a_k x^k = a_0 + a_1 x + a_2 x^2 + \cdots + a_k x^k + \cdots
$$

define uma função para cada $x$ dentro do seu **raio de convergência** $r$. A pergunta desta aula é: podemos derivar essa soma termo a termo, como se fosse um polinômio com infinitos termos? A resposta é sim, dentro do intervalo de convergência.

:::formula[Derivação termo a termo (proposição)]
Se $-r < x < r$, então

$$
f'(x) = a_1 + 2a_2 x + 3a_3 x^2 + \cdots + k a_k x^{k-1} + \cdots = \sum_{k=1}^{\infty} k\,a_k\,x^{k-1}.
$$
:::

Repare que o termo constante $a_0$ desaparece ao derivar, e cada termo $a_k x^k$ vira $k\,a_k\,x^{k-1}$, exatamente como na regra da potência aplicada a um polinômio.

### Séries de potências centradas em $c$

Podemos deslocar a série para um ponto $c \in \mathbb{R}$ qualquer, trocando $x$ por $x - c$. Esse é o caso geral que interessa para as séries de Taylor.

:::formula[Série de potências em torno de $c$ (proposição)]
Seja $c \in \mathbb{R}$ uma constante. Uma série de potências escrita na forma

$$
f(x) = \sum_{k=0}^{\infty} a_k (x-c)^k = a_0 + a_1 (x-c) + a_2 (x-c)^2 + \cdots + a_k (x-c)^k + \cdots
$$

satisfaz, para todo $x$ no raio de convergência, com $c - r < x < c + r$:

$$
f'(x) = a_1 + 2a_2 (x-c) + 3a_3 (x-c)^2 + \cdots + k\,a_k (x-c)^{k-1} + \cdots = \sum_{k=1}^{\infty} k\,a_k (x-c)^{k-1}.
$$

Além disso, vale que $f'(c) = a_1$.
:::

:::note[Por que $f'(c) = a_1$?]
Basta calcular a derivada e substituir $x = c$. Em $\sum k\,a_k (x-c)^{k-1}$, todos os termos com $k \geq 2$ contêm o fator $(x-c)^{k-1}$ com expoente positivo, então se anulam em $x = c$. Sobra apenas o termo com $k = 1$, que é $1 \cdot a_1 \cdot (x-c)^0 = a_1$.
:::

### Derivando mais vezes: descobrindo os coeficientes

A ideia central é derivar várias vezes e avaliar em $x = c$. Cada derivada "isola" um coeficiente.

**Segunda derivada.** Derivando $f'(x)$ de novo:

$$
f''(x) = 2a_2 + 3 \cdot 2\,a_3 (x-c) + \cdots + k(k-1)\,a_k (x-c)^{k-2} + \cdots = \sum_{k=2}^{\infty} k(k-1)\,a_k (x-c)^{k-2}.
$$

Em $x = c$, sobra só o termo $2a_2$, logo $f''(c) = 2a_2$.

**Terceira derivada.** Derivando mais uma vez:

$$
f'''(x) = 3 \cdot 2\,a_3 + \cdots + k(k-1)(k-2)\,a_k (x-c)^{k-3} + \cdots = \sum_{k=3}^{\infty} k(k-1)(k-2)\,a_k (x-c)^{k-3}.
$$

Em $x = c$, sobra só $3 \cdot 2\,a_3$, logo $f'''(c) = 3 \cdot 2\,a_3$.

**Ordem $n$.** Continuando o processo até uma derivada de ordem $n$ (com $n < k$), obtemos

$$
f^{(n)}(x) = \sum_{k=n}^{\infty} k(k-1)(k-2)\cdots(k-n+1)\,a_k\,(x-c)^{k-n}
$$

e, avaliando em $x = c$,

$$
f^{(n)}(c) = k(k-1)(k-2)\cdots(k-n+1)\,a_k.
$$

Agora, tomando $n = k$, o produto $k(k-1)\cdots 1 = k!$ aparece, e temos

$$
f^{(k)}(c) = k!\,a_k \quad\Longrightarrow\quad a_k = \frac{f^{(k)}(c)}{k!}.
$$

Esse é o resultado que sugere a definição a seguir: **os coeficientes de uma série de potências são determinados pelas derivadas da função em $c$.**

## 2. Série de Taylor {#taylor kicker="definição" toc="Série de Taylor"}

:::formula[Definição (Série de Taylor)]
Seja $f$ uma função que admite uma representação em forma de série de potências da forma

$$
f(x) = \sum_{k=0}^{\infty} a_k (x-c)^k,
$$

com raio de convergência $r > 0$. Então $f^{(k)}(c)$ existe para todo $k \in \mathbb{N}$ e

$$
a_k = \frac{f^{(k)}(c)}{k!}.
$$

Dessa forma:

$$
f(x) = f(c) + f'(c)(x-c) + \frac{f''(c)}{2!}(x-c)^2 + \cdots + \frac{f^{(k)}(c)}{k!}(x-c)^k + \cdots
$$
:::

:::note[Como ler a definição]
A série de Taylor é a série de potências cujos coeficientes são as derivadas de $f$ em $c$, divididas pelo fatorial da ordem. Ela é construída com informação *local*: só usamos derivadas no ponto $c$. Mesmo assim, a igualdade com $f$ vale no raio de convergência.
:::

:::warn[Atenção]
A definição diz que $f$ *admite* uma representação em série de potências. A série de Taylor é, portanto, a única representação possível dessa forma. Ela só representa $f$ dentro do seu raio de convergência: fora dele a soma pode não convergir, ou não coincidir com $f$.
:::

## 3. Série de Maclaurin {#maclaurin kicker="caso particular c = 0" toc="Série de Maclaurin"}

A série de Maclaurin é a série de Taylor centrada em $c = 0$. Ela é a forma mais usada na prática, porque as contas ficam mais simples.

:::formula[Definição (Série de Maclaurin)]
Seja $f$ uma função que admite uma representação em forma de série de potências da forma

$$
f(x) = \sum_{k=0}^{\infty} a_k x^k,
$$

com raio de convergência $r > 0$. Então $f^{(k)}(0)$ existe para todo $k \in \mathbb{N}$ e

$$
a_k = \frac{f^{(k)}(0)}{k!}.
$$

Dessa forma:

$$
f(x) = f(0) + f'(0)\,x + \frac{f''(0)}{2!}x^2 + \cdots + \frac{f^{(k)}(0)}{k!}x^k + \cdots
$$
:::

:::note[Método prático para Maclaurin]
Para achar a série de Maclaurin de uma função $f$, siga sempre os mesmos três passos:

1. Calcule as derivadas $f'(x), f''(x), f'''(x), \dots$ e identifique um padrão.
2. Avalie cada derivada em $x = 0$, obtendo $f^{(k)}(0)$.
3. Substitua na fórmula $\dfrac{f^{(k)}(0)}{k!}x^k$, some os termos e escreva a série com $\sum$.

Os próximos exemplos seguem exatamente esse roteiro.
:::

## 4. Exemplos de séries de Maclaurin {#exemplos kicker="prática guiada" toc="Exemplos de Maclaurin"}

::::example{n="1"}
#### Série de Maclaurin de $f(x) = e^x$

1. Derivando, obtemos $f'(x) = e^x$, $f''(x) = e^x$, e em geral $f^{(k)}(x) = e^x$ para qualquer ordem $k$.

2. Como $e^0 = 1$, temos $f^{(k)}(0) = 1$ para todo $k$.

3. Substituindo na fórmula, $\dfrac{f^{(k)}(0)}{k!}x^k = \dfrac{x^k}{k!}$.

4. Somando todos os termos:

   $$
   e^x = 1 + x + \frac{x^2}{2!} + \cdots + \frac{x^k}{k!} + \cdots
   $$

:::result
$$
e^x = \sum_{k=0}^{\infty} \frac{x^k}{k!}
$$
:::
::::

::::example{n="2"}
#### Série de Maclaurin de $f(x) = e^{-x}$

1. A derivada de ordem ímpar de $e^{-x}$ é $-e^{-x}$, e a derivada de ordem par é $e^{-x}$. Assim, $f^{(k)}(x) = (-1)^k e^{-x}$.

2. Como $e^0 = 1$, temos $f^{(k)}(0) = (-1)^k$.

3. Substituindo na fórmula, $\dfrac{(-1)^k}{k!}x^k$.

4. Somando os termos, os sinais alternam:

   $$
   e^{-x} = 1 - x + \frac{x^2}{2!} - \frac{x^3}{3!} + \cdots + (-1)^k\frac{x^k}{k!} + \cdots
   $$

:::result
$$
e^{-x} = \sum_{k=0}^{\infty} (-1)^k \frac{x^k}{k!}
$$
:::
::::

::::example{n="3"}
#### Série de Maclaurin de $f(x) = \operatorname{senh} x$

1. Sabemos que $f(x) = \operatorname{senh} x \Rightarrow f'(x) = \cosh x$, e que $f'(x) = \cosh x \Rightarrow f''(x) = \operatorname{senh} x$. O ciclo se repete a cada duas derivadas.

2. Note que $\operatorname{senh} 0 = 0$ e $\cosh 0 = 1$. Logo, as derivadas de ordem par em $0$ valem $0$, e as de ordem ímpar valem $1$.

3. Só os termos de ordem ímpar sobrevivem, então a série tem somente potências ímpares, $x^{2k+1}$, com fatorial $(2k+1)!$.

4. Escrevendo a soma:

   $$
   \operatorname{senh} x = x + \frac{x^3}{3!} + \frac{x^5}{5!} + \cdots + \frac{x^{2k+1}}{(2k+1)!} + \cdots
   $$

:::result
$$
\operatorname{senh} x = \sum_{k=0}^{\infty} \frac{x^{2k+1}}{(2k+1)!}
$$
:::
::::

::::example{n="4"}
#### Série de Maclaurin de $f(x) = \cosh x$

1. Sabemos que $f(x) = \cosh x \Rightarrow f'(x) = \operatorname{senh} x$, e que $f'(x) = \operatorname{senh} x \Rightarrow f''(x) = \cosh x$.

2. Note que $\operatorname{senh} 0 = 0$ e $\cosh 0 = 1$. Logo, as derivadas de ordem ímpar em $0$ valem $0$, e as de ordem par valem $1$ (com sinal positivo, pois $\operatorname{senh}$ e $\cosh$ não alternam sinal).

3. Restam somente as potências pares, $x^{2k}$, com fatorial $(2k)!$.

4. Escrevendo a soma:

   $$
   \cosh x = 1 + \frac{x^2}{2!} + \frac{x^4}{4!} + \cdots + \frac{x^{2k}}{(2k)!} + \cdots
   $$

:::result
$$
\cosh x = \sum_{k=0}^{\infty} \frac{x^{2k}}{(2k)!}
$$
:::
::::

::::example{n="5"}
#### Série de Maclaurin de $f(x) = \operatorname{sen} x$

1. Sabemos que $f(x) = \operatorname{sen} x \Rightarrow f'(x) = \cos x$, e que $f'(x) = \cos x \Rightarrow f''(x) = -\operatorname{sen} x$.

2. Note que $\operatorname{sen} 0 = 0$ e $\cos 0 = 1$. As derivadas de ordem par em $0$ valem $0$. As de ordem ímpar valem $1, 0, -1, 0, 1, \dots$, isto é, alternam o sinal a cada duas derivadas.

3. Restam somente as potências ímpares $x^{2k+1}$, com coeficiente $(-1)^k$ e fatorial $(2k+1)!$.

4. Escrevendo a soma, os sinais alternam:

   $$
   \operatorname{sen} x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \cdots + (-1)^k\frac{x^{2k+1}}{(2k+1)!} + \cdots
   $$

:::result
$$
\operatorname{sen} x = \sum_{k=0}^{\infty} (-1)^k \frac{x^{2k+1}}{(2k+1)!}
$$
:::
::::

::::example{n="6"}
#### Série de Maclaurin de $f(x) = \cos x$

1. Sabemos que $f(x) = \cos x \Rightarrow f'(x) = -\operatorname{sen} x$, e que $f'(x) = -\operatorname{sen} x \Rightarrow f''(x) = -\cos x$.

2. Note que $\operatorname{sen} 0 = 0$ e $\cos 0 = 1$. As derivadas de ordem ímpar em $0$ valem $0$. As de ordem par valem $1, -1, 1, -1, \dots$, alternando o sinal a cada duas derivadas.

3. Restam somente as potências pares $x^{2k}$, com coeficiente $(-1)^k$ e fatorial $(2k)!$.

4. Escrevendo a soma:

   $$
   \cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \cdots + (-1)^k\frac{x^{2k}}{(2k)!} + \cdots
   $$

:::result
$$
\cos x = \sum_{k=0}^{\infty} (-1)^k \frac{x^{2k}}{(2k)!}
$$
:::
::::

::::example{n="7"}
#### Calculando $\pi$ com a série de $\arctan x$

**Enunciado.** A partir da série de Maclaurin de $f(x) = \arctan x$, determine uma representação para o número $\pi$ como uma soma infinita.

1. Da aula anterior, sabemos que a forma de $\arctan x$ em séries de potências é

   $$
   \arctan x = x - \frac{x^3}{3} + \frac{x^5}{5} - \frac{x^7}{7} + \cdots + (-1)^k\frac{x^{2k+1}}{2k+1} + \cdots
   $$

2. A ideia é substituir $x = 1$ na série. Para isso precisamos do valor de $\arctan 1$.

3. Como $\arctan 1 = \dfrac{\pi}{4}$, a substituição dá

   $$
   \frac{\pi}{4} = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots + (-1)^k\frac{1}{2k+1} + \cdots
   $$

4. Multiplicando os dois lados por $4$, isolamos $\pi$.

:::result
$$
\pi = 4 - \frac{4}{3} + \frac{4}{5} - \frac{4}{7} + \cdots + (-1)^k\frac{4}{2k+1} + \cdots
$$
:::

:::note[Observação sobre o ponto $x = 1$]
O ponto $x = 1$ fica na borda do intervalo de convergência da série de $\arctan x$. Ali a série ainda converge, porque seus termos alternam de sinal e diminuem em módulo, mas o slide não entra nesse detalhe. A soma infinita obtida é uma representação de $\pi$, e não uma forma de calcular $\pi$ rapidamente: ela converge devagar.
:::
::::

## 5. Equação de Euler e identidade de Euler {#euler kicker="uma ponte entre séries e complexos" toc="Euler"}

Agora vamos, a título de ilustração, entrar por um momento no mundo das variáveis complexas. O objetivo é demonstrar a **equação de Euler** e, a partir dela, obter a **identidade de Euler**. Para isso, usamos $i = \sqrt{-1}$ e a série de Maclaurin de $f(x) = e^{ix}$.

::::example{n="8"}
#### Série de Maclaurin de $f(x) = e^{ix}$ (ilustração)

1. Primeiro, calculamos as derivadas e as avaliamos em $0$:

   $$
   \begin{aligned}
   f(x) &= e^{ix} & \Rightarrow f(0) &= 1 \\
   f'(x) &= i\,e^{ix} & \Rightarrow f'(0) &= i \\
   f''(x) &= -e^{ix} & \Rightarrow f''(0) &= -1 \\
   f'''(x) &= -i\,e^{ix} & \Rightarrow f'''(0) &= -i \\
   f^{(4)}(x) &= e^{ix} & \Rightarrow f^{(4)}(0) &= 1
   \end{aligned}
   $$

2. O padrão se repete a cada quatro derivadas, pois multiplicamos por $i$ a cada derivação e $i^4 = 1$.

3. Montamos a série de Maclaurin com esses valores:

   $$
   e^{ix} = 1 + ix - \frac{x^2}{2!} - i\frac{x^3}{3!} + \frac{x^4}{4!} + \cdots
   $$

4. Fatoramos o termo $i$ e agrupamos os termos reais e os termos com $i$:

   $$
   e^{ix} = \left(1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \cdots\right) + i\left(x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \cdots\right)
   $$

5. A primeira soma infinita é a série de Maclaurin de $\cos x$, e a segunda é a série de Maclaurin de $\operatorname{sen} x$ (exemplos 5 e 6). Logo:

   $$
   e^{ix} = \cos x + i\,\operatorname{sen} x
   $$

:::result
$$
e^{ix} = \cos x + i\,\operatorname{sen} x
$$
:::
::::

:::formula[Equação de Euler]
Para todo $x \in \mathbb{R}$,

$$
e^{ix} = \cos x + i\,\operatorname{sen} x.
$$

A equação leva o nome do matemático suíço Leonhard Euler (1707–1783), que foi o matemático mais prolífero de todos os tempos.
:::

Uma particularidade dessa equação aparece quando tomamos $x = \pi$:

$$
e^{i\pi} = \cos \pi + i\,\operatorname{sen}\pi = -1 + i \cdot 0 = -1.
$$

Daí,

$$
e^{i\pi} = -1 \quad\Rightarrow\quad e^{i\pi} + 1 = 0.
$$

:::formula[Identidade de Euler]
$$
e^{i\pi} + 1 = 0
$$
:::

:::note[Por que a identidade é tão bonita?]
A identidade de Euler reúne, em uma única equação simples, algumas das constantes mais importantes da matemática. Cada uma representa uma área:

- o número $e$ representa o Cálculo (ou a Análise);
- o número $\pi$ representa a Geometria;
- o número $i$ representa a Álgebra;
- os números $0$ e $1$ representam a Aritmética.
:::

## Exercícios propostos {#exercicios kicker="pratique" toc="Exercícios"}

Os exercícios abaixo são os propostos nos slides, sem resolução. Use a equação de Euler como ferramenta principal.

**Exercício 1.** A partir da equação de Euler, mostre que

$$
i = e^{i(\pi/2)}.
$$

:::note[Dica]
Aplique a equação de Euler com $x = \dfrac{\pi}{2}$ e lembre-se de quanto valem $\cos\dfrac{\pi}{2}$ e $\operatorname{sen}\dfrac{\pi}{2}$.
:::

**Exercício 2.** A partir da equação de Euler, mostre que

$$
i^{\,i} = e^{-\pi/2}.
$$

:::note[Dica]
Use o resultado do exercício anterior para escrever a base $i$ como $e^{i(\pi/2)}$, e depois pense em como a potência com expoente $i$ se comporta sobre essa forma exponencial.
:::

## Referências {#referencias kicker="para aprofundar" toc="Referências"}

Os slides indicam as seguintes referências bibliográficas:

- ANTON, Howard. *Cálculo*, volume 1, 10. ed. Porto Alegre: Bookman, 2014.
- LEITHOLD, Louis. *O Cálculo com Geometria Analítica*, 3. ed. São Paulo: Harbra, 1994.
- SWOKOWSKI, Earl William. *Cálculo com Geometria Analítica*, 2. ed. São Paulo: Makron Books, 1994.
- THOMAS, George B. *Cálculo*, volume 1, 11. ed. São Paulo: Pearson, 2009.

## Resumo em um relance {#resumo kicker="para revisar rápido" toc="Resumo rápido"}

:::cheat
#### Derivada de série de potências

Se $-r < x < r$, então $f'(x) = \sum_{k=1}^{\infty} k\,a_k\,x^{k-1}$. Em torno de $c$: $f'(x) = \sum_{k=1}^{\infty} k\,a_k\,(x-c)^{k-1}$ para $c-r<x<c+r$, e $f'(c) = a_1$.

#### Coeficientes pelas derivadas

$f^{(n)}(c) = k(k-1)\cdots(k-n+1)\,a_k$. Com $n=k$: $f^{(k)}(c) = k!\,a_k$, logo $a_k = \dfrac{f^{(k)}(c)}{k!}$.

#### Série de Taylor

$f(x) = \sum_{k=0}^{\infty} \dfrac{f^{(k)}(c)}{k!}(x-c)^k = f(c) + f'(c)(x-c) + \dfrac{f''(c)}{2!}(x-c)^2 + \cdots$

#### Série de Maclaurin ($c = 0$)

$f(x) = \sum_{k=0}^{\infty} \dfrac{f^{(k)}(0)}{k!}x^k = f(0) + f'(0)x + \dfrac{f''(0)}{2!}x^2 + \cdots$

#### Séries básicas de Maclaurin

$e^x = \sum \dfrac{x^k}{k!}$ · $e^{-x} = \sum (-1)^k \dfrac{x^k}{k!}$ · $\operatorname{senh} x = \sum \dfrac{x^{2k+1}}{(2k+1)!}$ · $\cosh x = \sum \dfrac{x^{2k}}{(2k)!}$ · $\operatorname{sen} x = \sum (-1)^k \dfrac{x^{2k+1}}{(2k+1)!}$ · $\cos x = \sum (-1)^k \dfrac{x^{2k}}{(2k)!}$ · $\arctan x = \sum (-1)^k \dfrac{x^{2k+1}}{2k+1}$

#### π por série

$\pi = 4\sum_{k=0}^{\infty} \dfrac{(-1)^k}{2k+1} = 4 - \dfrac{4}{3} + \dfrac{4}{5} - \cdots$ (obtido de $\arctan x$ em $x=1$).

#### Equação e identidade de Euler

$e^{ix} = \cos x + i\,\operatorname{sen} x$ · $e^{i\pi} + 1 = 0$.
:::
