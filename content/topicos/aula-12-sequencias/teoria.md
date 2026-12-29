---
title: "Aula 12 · Sequências numéricas"
number: "12"
summary: "Sequências numéricas como funções de N em R, sua monotonia, definição por recorrência, limite de uma sequência e os limites notáveis usados para decidir convergência."
status: "available"
eyebrow: "cálculo ii · slides da aula"
lede: "Estude cada exemplo com calma: quase todo cálculo de limite de sequência se apoia em reconhecer uma função de x cujo limite você já sabe calcular."
---

## 1. Sequências como funções {#definicao}

### Definição de sequência {#sequencia}

Antes de qualquer cálculo, precisamos saber o que é uma sequência numérica. Ela é uma função comum, só que com um domínio especial: os números naturais.

:::formula[Definição (sequência)]
Denomina-se sequência uma função $s$ cujo domínio é o conjunto $\mathbb{N}$ dos números naturais e cujo contradomínio é o conjunto $\mathbb{R}$ dos números reais. Denota-se essa função por

$$
s : \mathbb{N} \longrightarrow \mathbb{R}, \qquad n \longmapsto s(n) = a_n .
$$
:::

Cada natural $n$ é associado a um único real $a_n$, chamado de termo de índice $n$.

### Notação {#notacao}

:::note[Observação]
A sequência também pode ser denotada por $(a_n)_{n\in\mathbb{N}}$ ou simplesmente $(a_n)$.
:::

:::note[Observação]
Pode-se também denotar a sequência expondo seus termos um a um, da seguinte forma:

$$
(a_n) = a_1, a_2, a_3, \ldots, a_n, \ldots
$$
:::

### Sequências infinitas {#infinitas}

:::note[Observação]
Trataremos aqui, em geral, de sequências infinitas, isto é, sequências que possuem infinitos termos.
:::

## 2. Termos e monotonia: primeiros exemplos {#termos}

Para apresentar os termos de uma sequência dada pela sua fórmula geral, basta associar a cada $n \in \mathbb{N}$ o seu valor correspondente. Os exemplos abaixo seguem exatamente essa ideia.

::::example{n="1"}
#### Termos de $\left(\dfrac{n}{n+1}\right)$

1. Associamos a cada $n$ o seu valor correspondente:

   $$
   a_1 = \frac{1}{1+1} = \frac{1}{2}, \qquad a_2 = \frac{2}{2+1} = \frac{2}{3}, \qquad a_3 = \frac{3}{3+1} = \frac{3}{4}, \qquad a_4 = \frac{4}{4+1} = \frac{4}{5}.
   $$

2. De maneira geral, a sequência é dada por

   $$
   (a_n) = \frac{1}{2}, \frac{2}{3}, \frac{3}{4}, \frac{4}{5}, \frac{5}{6}, \ldots, \frac{n}{n+1}, \ldots
   $$

3. Também pode-se expressar em forma decimal:

   $$
   (a_n) = 0{,}5,\ 0{,}666\ldots,\ 0{,}75,\ 0{,}8,\ \ldots,\ \frac{n}{n+1},\ \ldots
   $$

:::result
$\displaystyle (a_n) = \frac{1}{2}, \frac{2}{3}, \frac{3}{4}, \frac{4}{5}, \ldots$
:::
::::

:::note[Observação]
Note que a sequência $(a_n)$ é crescente, ou seja, $a_n < a_{n+1}$ qualquer que seja $n \in \mathbb{N}$. Cada termo é maior que o anterior: os valores se aproximam de $1$ sem nunca ultrapassá-lo.
:::

::::example{n="2"}
#### Termos de $\left(\dfrac{1}{n^2}\right)$

1. Associamos a cada $n$ o seu valor correspondente:

   $$
   b_1 = \frac{1}{1^2} = 1, \qquad b_2 = \frac{1}{2^2} = \frac{1}{4}, \qquad b_3 = \frac{1}{3^2} = \frac{1}{9}, \qquad b_4 = \frac{1}{4^2} = \frac{1}{16}.
   $$

2. De maneira geral, a sequência é dada por

   $$
   (b_n) = 1, \frac{1}{4}, \frac{1}{9}, \frac{1}{16}, \frac{1}{25}, \ldots, \frac{1}{n^2}, \ldots
   $$

3. Em forma decimal:

   $$
   (b_n) = 1, 0{,}25, 0{,}111\ldots, 0{,}0625, \ldots, \frac{1}{n^2}, \ldots
   $$

:::result
$\displaystyle (b_n) = 1, \frac{1}{4}, \frac{1}{9}, \frac{1}{16}, \ldots$
:::
::::

:::note[Observação]
Note que a sequência $(b_n)$ é decrescente, ou seja, $b_n > b_{n+1}$ qualquer que seja $n \in \mathbb{N}$.
:::

::::example{n="3"}
#### Termos de $\big((-2)^n\big)$

1. Associamos a cada $n$ o seu valor correspondente:

   $$
   c_1 = (-2)^1 = -2, \qquad c_2 = (-2)^2 = 4, \qquad c_3 = (-2)^3 = -8, \qquad c_4 = (-2)^4 = 16, \qquad c_5 = (-2)^5 = -32.
   $$

2. De maneira geral, a sequência é dada por

   $$
   (c_n) = -2, 4, -8, 16, -32, \ldots, (-2)^n, \ldots
   $$

:::result
$\displaystyle (c_n) = -2, 4, -8, 16, -32, \ldots$
:::
::::

:::note[Observação]
Note que a sequência $(c_n)$ é alternada, ou seja, nem é crescente nem é decrescente. Os sinais dos termos se alternam entre negativo e positivo.
:::

::::example{n="4"}
#### A sequência $\left(\operatorname{sen}\dfrac{n\pi}{2}\right)$ é limitada

Vamos mostrar que a sequência $(x_n) = \operatorname{sen}\left(\dfrac{n\pi}{2}\right)$, para todo $n \in \mathbb{N}$, é limitada.

1. Calculamos os primeiros termos:

   $$
   x_1 = \operatorname{sen}\frac{\pi}{2} = 1, \qquad x_2 = \operatorname{sen}(\pi) = 0, \qquad x_3 = \operatorname{sen}\frac{3\pi}{2} = -1, \qquad x_4 = \operatorname{sen}(2\pi) = 0,
   $$

   $$
   x_5 = \operatorname{sen}\frac{5\pi}{2} = 1, \qquad x_6 = \operatorname{sen}(3\pi) = 0.
   $$

2. Prosseguindo com esse raciocínio, os valores se repetem em um padrão de período $4$:

   $$
   \operatorname{sen}\left(\frac{n\pi}{2}\right) =
   \begin{cases}
   1, & \text{se } n = 1, 5, 9, 13, \ldots, \\
   -1, & \text{se } n = 3, 7, 11, 15, \ldots, \\
   0, & \text{se } n = 2, 4, 6, 8, \ldots .
   \end{cases}
   $$

3. Em todos os casos, $x_n \in \{-1, 0, 1\}$. Como esse conjunto está contido no intervalo $[-1, 1]$, temos $x_n \in [-1, 1]$ qualquer que seja $n \in \mathbb{N}$.

:::result
A sequência $(x_n)$ é limitada, pois $x_n \in [-1, 1]$ para todo $n \in \mathbb{N}$.
:::
::::

::::example{n="5"}
#### Termos de $(3)$

1. Associamos a cada $n$ o seu valor correspondente:

   $$
   d_1 = 3, \qquad d_2 = 3, \qquad d_3 = 3, \qquad d_4 = 3, \qquad d_5 = 3.
   $$

2. De maneira geral, a sequência é dada por

   $$
   (d_n) = 3, 3, 3, 3, 3, \ldots, 3, \ldots
   $$

:::result
$\displaystyle (d_n) = 3, 3, 3, 3, 3, \ldots$
:::
::::

:::note[Observação]
Note que a sequência $(d_n)$ é constante, ou seja, não crescente e não decrescente, simultaneamente.
:::

:::warn[Cuidado com a palavra "constante"]
A frase do slide deve ser lida com cuidado. Com as definições estritas, $a_n < a_{n+1}$ para crescente e $a_n > a_{n+1}$ para decrescente, uma sequência constante não é crescente nem decrescente. Com as definições amplas, $a_n \le a_{n+1}$ (não decrescente) e $a_n \ge a_{n+1}$ (não crescente), uma sequência constante é, ao mesmo tempo, não crescente e não decrescente. Em qualquer leitura, o que importa é que $(d_n)$ não cresce nem decresce de fato.
:::

::::example{n="6"}
#### Termos de $\left(\lfloor \pi + \tfrac{n}{2} \rfloor\right)$

A sequência $(x_n) = \left\lfloor \pi + \dfrac{n}{2} \right\rfloor$ é não decrescente. Aqui $\lfloor x \rfloor$ denota a parte inteira de $x$, isto é, o maior inteiro menor ou igual a $x$.

1. Calculamos os primeiros termos, lembrando que $\pi \approx 3{,}14159$:

   $$
   x_1 = \left\lfloor \pi + \tfrac{1}{2} \right\rfloor = 3, \qquad x_2 = \lfloor \pi + 1 \rfloor = 4, \qquad x_3 = \left\lfloor \pi + \tfrac{3}{2} \right\rfloor = 4,
   $$

   $$
   x_4 = \lfloor \pi + 2 \rfloor = 5, \qquad x_5 = \left\lfloor \pi + \tfrac{5}{2} \right\rfloor = 5, \qquad \ldots
   $$

2. Observe o padrão: os termos sobem em um passo e ficam iguais no passo seguinte, sem nunca diminuir.

:::result
$\displaystyle (x_n) = 3, 4, 4, 5, 5, \ldots$ é uma sequência não decrescente.
:::
::::

:::note[Observação]
Note que a sequência $(x_n)$ é não decrescente, ou seja, $x_n \le x_{n+1}$ qualquer que seja $n \in \mathbb{N}$. Aqui a desigualdade aceita a igualdade, por isso dizemos "não decrescente" e não "crescente".
:::

:::note[Observação]
A sequência dada por $(x_n) = \left\lfloor \pi - \dfrac{n}{2} \right\rfloor$, em que $\lfloor x \rfloor$ denota a parte inteira de $x$, é não crescente.
:::

## 3. Sequências definidas por recorrência {#recorrencia}

Uma outra forma de definir sequências é por recorrência. Nesse caso, para determinar os termos da sequência, precisamos conhecer um dos termos e uma regra que permita determinar os demais a partir desse termo conhecido. Vejamos como isso funciona.

::::example{n="7"}
#### Os 5 primeiros termos de $a_1 = 3$ e $a_{n+1} = 2a_n$

Determine os 5 primeiros termos da sequência $(a_n)$ em que $a_1 = 3$ e $a_{n+1} = 2a_n$ para $n \ge 1$.

1. Já sabemos que $a_1 = 3$. Para determinar $a_2$, substituímos $n$ por $1$ na recorrência:

   $$
   a_{n+1} = 2a_n \;\Rightarrow\; a_{1+1} = 2a_1 \;\Rightarrow\; a_2 = 2 \cdot 3 \;\Rightarrow\; a_2 = 6.
   $$

2. Analogamente, para determinar $a_3$, substituímos $n$ por $2$:

   $$
   a_{n+1} = 2a_n \;\Rightarrow\; a_{2+1} = 2a_2 \;\Rightarrow\; a_3 = 2 \cdot 6 \;\Rightarrow\; a_3 = 12.
   $$

3. Para $a_4$, substituímos $n$ por $3$:

   $$
   a_{n+1} = 2a_n \;\Rightarrow\; a_{3+1} = 2a_3 \;\Rightarrow\; a_4 = 2 \cdot 12 \;\Rightarrow\; a_4 = 24.
   $$

4. Por fim, para $a_5$, substituímos $n$ por $4$:

   $$
   a_{n+1} = 2a_n \;\Rightarrow\; a_{4+1} = 2a_4 \;\Rightarrow\; a_5 = 2 \cdot 24 \;\Rightarrow\; a_5 = 48.
   $$

5. Desse modo, a sequência é dada por

   $$
   (a_n) = 3, 6, 12, 24, 48, \ldots
   $$

:::result
$\displaystyle (a_n) = 3, 6, 12, 24, 48, \ldots$
:::
::::

:::note[Observação]
Essa recorrência é chamada de homogênea, pois não possui termo independente: todos os termos dependem do índice $n$ em questão.
:::

### Fórmula geral a partir da recorrência {#formula-geral}

É possível encontrar uma expressão que nos permita calcular todos os termos dessa sequência em função apenas do índice $n$. Para isso, escrevemos a recorrência para cada índice:

$$
\begin{aligned}
a_2 &= 2a_1 \\
a_3 &= 2a_2 \\
a_4 &= 2a_3 \\
&\ \ \vdots \\
a_n &= 2a_{n-1}
\end{aligned}
$$

Multiplicando essas $n-1$ igualdades, obtemos

$$
a_2 a_3 a_4 \cdots a_{n-1} a_n = 2^{n-1} \, a_1 a_2 a_3 \cdots a_{n-1}.
$$

Cancelando os termos semelhantes que aparecem dos dois lados, ficamos com

$$
a_n = 2^{n-1} a_1 \;\Rightarrow\; a_n = 3 \cdot 2^{n-1}.
$$

:::result
$\displaystyle a_n = 3 \cdot 2^{n-1}$
:::

Em outras palavras, a sequência do exemplo anterior poderia ser definida por $(a_n) = 3 \cdot 2^{n-1}$, sem precisar calcular os termos um a um.

## 4. Limite de uma sequência {#limite}

Do mesmo jeito que se define o limite de funções reais, o conceito de limite de uma sequência está bem definido. Vejamos a definição.

:::formula[Definição (limite de uma sequência)]
Uma sequência $(a_n)$ tem por limite o número real $L$ quando, dado $\varepsilon > 0$, existe $n_0 \in \mathbb{N}$ tal que

$$
|a_n - L| < \varepsilon \qquad \text{para todo } n \ge n_0 .
$$
:::

:::note[Notação]
Quando a sequência tem limite $L$, escrevemos $\lim_{n\to\infty} a_n = L$. Esta é a notação padrão para o limite que a definição acima descreve.
:::

### Interpretação analítica {#analitica}

Para entender a definição analiticamente, considere a desigualdade $|x_n - a| < \varepsilon$ para $n$ a partir de $n_0$. Pelas propriedades de módulo, ela equivale a:

1. $|x_n - a| < \varepsilon$ significa $-\varepsilon < x_n - a < \varepsilon$;
2. somando $a$ em todos os membros, temos $a - \varepsilon < x_n < a + \varepsilon$;
3. portanto, $x_n \in (a - \varepsilon,\ a + \varepsilon)$ para todo $n$ a partir de $n_0$.

Em outras palavras, dado $\varepsilon$ tão pequeno quanto se deseje, sempre é possível exibir um elemento da sequência que está no interior do intervalo $(a - \varepsilon,\ a + \varepsilon)$, a partir de um certo índice $n_0$.

:::note[Observação]
O slide usa "$n > n_0$" na interpretação analítica e "$n \ge n_0$" na definição. Essa diferença não altera o conceito: basta trocar $n_0$ por $n_0 + 1$ para passar de uma forma à outra.
:::

### Interpretação geométrica {#geometrica}

O slide traz, neste ponto, a figura "O limite de uma sequência" (elaborada no GeoGebra). Ela ilustra a situação descrita no texto: o intervalo $(a - \varepsilon,\ a + \varepsilon)$ em torno do limite, e os termos da sequência que, a partir do índice $n_0$, permanecem dentro desse intervalo. A figura não está disponível em formato de texto, então descrevemos aqui apenas o seu conteúdo conceitual.

### Sequências divergentes {#divergentes}

:::note[Observação]
Se não existe um número real $L$ que cumpra a definição anterior, diz-se que a sequência $(a_n)$ diverge.
:::

:::note[Observação]
Quando $\lim_{n\to\infty} a_n = \pm\infty$, diz-se também que a sequência $(a_n)$ diverge.
:::

:::note[Para pensar]
Divergir não significa necessariamente crescer sem limite. Uma sequência também diverge quando oscila entre valores diferentes sem se aproximar de nenhum $L$, como veremos no Exemplo 10.
:::

### Proposição: limite de uma função e limite de uma sequência {#proposicao}

:::formula[Proposição]
Seja $(a_n)$ uma sequência, $f(n) = a_n$, e suponha que $f(x)$ está bem definida para todo $x \ge 1$. Então:

1. $\displaystyle\lim_{x\to\infty} f(x) = L \;\Rightarrow\; \lim_{n\to\infty} f(n) = L$;
2. $\displaystyle\lim_{x\to\infty} f(x) = \pm\infty \;\Rightarrow\; \lim_{n\to\infty} f(n) = \pm\infty$.
:::

:::note[Ideia central]
A proposição permite calcular o limite de uma sequência usando as ferramentas de limite de funções reais, como a regra de L'Hôpital. Basta trocar $n$ por $x$ na fórmula, calcular o limite da função e voltar à sequência.
:::

:::warn[Cuidado com o sentido da proposição]
A proposição é uma implicação de um só sentido, do limite da função para o limite da sequência. Ela só pode ser usada quando $f(x)$ está bem definida para todo $x \ge 1$. Se a fórmula não se estende a uma função real, como acontece com $(-1)^{n-1}$, não use esta proposição: trate a sequência diretamente, como no Exemplo 10.
:::

## 5. Exemplos de convergência e divergência {#exemplos-limite}

::::example{n="8"}
#### Convergência de $\left(1 + \dfrac{1}{n}\right)$

Se $a_n = 1 + \dfrac{1}{n}$, determine se a sequência $(a_n)$ converge ou diverge.

1. Trabalhamos com a função $f(x) = 1 + \dfrac{1}{x}$, que está bem definida para todo $x \ge 1$.

2. Calculamos o limite da função:

   $$
   \lim_{x\to\infty} f(x) = \lim_{x\to\infty} \left(1 + \frac{1}{x}\right) = 1 + 0 = 1.
   $$

3. Pela proposição anterior, a sequência $(a_n)$ converge para $1$.

:::result{kind="converge"}
$\displaystyle \lim_{n\to\infty}\left(1 + \frac{1}{n}\right) = 1$, logo a sequência converge.
:::
::::

::::example{n="9"}
#### Divergência de $\left(\dfrac{n^2}{4} - 1\right)$

Se $a_n = \dfrac{n^2}{4} - 1$, determine se a sequência $(a_n)$ converge ou diverge.

1. Trabalhamos com a função $f(x) = \dfrac{x^2}{4} - 1$, que está bem definida para todo $x \ge 1$.

2. Calculamos o limite da função:

   $$
   \lim_{x\to\infty} f(x) = \lim_{x\to\infty} \left(\frac{x^2}{4} - 1\right) = \infty - 1 = \infty.
   $$

3. Pela proposição anterior, a sequência $(a_n)$ diverge.

:::result{kind="diverge"}
$\displaystyle \lim_{n\to\infty}\left(\frac{n^2}{4} - 1\right) = \infty$, logo a sequência diverge.
:::
::::

::::example{n="10"}
#### Divergência de $\big((-1)^{n-1}\big)$

Se $a_n = (-1)^{n-1}$, determine se a sequência $(a_n)$ converge ou diverge.

1. Para cada $n \in \mathbb{N}$, os termos da sequência são

   $$
   (a_n) = (1, -1, 1, -1, 1, -1, \ldots).
   $$

2. Os termos ficam alternando entre $1$ e $-1$ e não se aproximam de um único número real $L$. Por isso, a sequência diverge.

:::result{kind="diverge"}
A sequência $\big((-1)^{n-1}\big)$ diverge, pois oscila entre $1$ e $-1$.
:::
::::

::::example{n="11"}
#### Convergência de $\left(\dfrac{5n}{e^{2n}}\right)$

Se $a_n = \dfrac{5n}{e^{2n}}$, determine se a sequência $(a_n)$ converge ou diverge.

1. Trabalhamos com a função $f(x) = \dfrac{5x}{e^{2x}}$, que está bem definida para todo $x \ge 1$.

2. Ao calcular o limite, obtemos uma indeterminação do tipo $\dfrac{\infty}{\infty}$:

   $$
   \lim_{x\to\infty} f(x) = \lim_{x\to\infty} \frac{5x}{e^{2x}} = \frac{\infty}{\infty}.
   $$

3. Podemos "quebrar" essa indeterminação aplicando a regra de L'Hôpital, que deriva numerador e denominador separadamente:

   $$
   \lim_{x\to\infty} f(x) = \lim_{x\to\infty} \frac{5}{2e^{2x}} = 0.
   $$

4. Pela proposição anterior, a sequência $(a_n)$ converge para $0$.

:::result{kind="converge"}
$\displaystyle \lim_{n\to\infty}\frac{5n}{e^{2n}} = 0$, logo a sequência converge.
:::
::::

::::example{n="12"}
#### Mostre que $\displaystyle\lim_{n\to\infty}\frac{\cos n}{n} = 0$

Vamos usar o teorema do confronto. Para isso, consideramos a função real $f : \mathbb{R} \to \mathbb{R}$, $f(x) = \cos x$.

1. Como $-1 \le \cos x \le 1$, dividindo tudo por $x > 0$ (lembrando que $x$ cresce para o infinito), obtemos

   $$
   -\frac{1}{x} \le \frac{\cos x}{x} \le \frac{1}{x}.
   $$

2. Tomando o limite com $x \to \infty$ nas três expressões, $\displaystyle\lim_{x\to\infty} \left(-\frac{1}{x}\right) = 0$ e $\displaystyle\lim_{x\to\infty} \frac{1}{x} = 0$, logo

   $$
   0 \le \lim_{x\to\infty} \frac{\cos x}{x} \le 0.
   $$

3. Pelo teorema do confronto, $\displaystyle\lim_{x\to\infty} \frac{\cos x}{x} = 0$. Trocando $x$ por $n$, concluímos que $\displaystyle\lim_{n\to\infty} \frac{\cos n}{n} = 0$.

:::result
$\displaystyle \lim_{n\to\infty}\frac{\cos n}{n} = 0$
:::
::::

:::note[Observação]
No slide, os passos usam $x$ e $n$ de forma alternada. A ideia é sempre a mesma: a variável $x$ é real e a sequência é obtida tomando $x = n$ no final.
:::

::::example{n="13"}
#### Mostre que $\displaystyle\lim_{n\to\infty}(-1)^n \cdot \frac{1}{n} = 0$

1. Para todo $n \in \mathbb{N}$, vale

   $$
   -1 \le (-1)^n \le 1.
   $$

2. Multiplicando por $\dfrac{1}{n} > 0$, obtemos

   $$
   -\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
   $$

3. Tomando o limite com $n \to \infty$ nas duas extremidades, ambas tendem a $0$. Pelo teorema do confronto,

   $$
   \lim_{n\to\infty} \frac{(-1)^n}{n} = 0.
   $$

:::result
$\displaystyle \lim_{n\to\infty}(-1)^n \cdot \frac{1}{n} = 0$
:::
::::

::::example{n="14"}
#### Convergência ou divergência de $\left(\dfrac{n+1}{n-1}\right)^n$

A sequência cujo termo geral é

$$
a_n = \left(\frac{n+1}{n-1}\right)^n
$$

é convergente ou divergente? Em caso de convergência, qual o limite dessa sequência?

1. Aplicamos $\ln$ em ambos os membros da igualdade, pois $\ln$ é uma função injetiva:

   $$
   \ln a_n = \ln \left(\frac{n+1}{n-1}\right)^n = n \ln \left(\frac{n+1}{n-1}\right) = \frac{\ln \left(\dfrac{n+1}{n-1}\right)}{\dfrac{1}{n}}.
   $$

2. Passamos ao limite com $n \to \infty$:

   $$
   \lim_{n\to\infty} \ln a_n = \lim_{n\to\infty} \frac{\ln \left(\dfrac{n+1}{n-1}\right)}{\dfrac{1}{n}}.
   $$

   Essa expressão é da forma $\dfrac{0}{0}$, então aplicamos a regra de L'Hôpital. Derivando o numerador e o denominador em relação a $n$, obtemos $-\dfrac{2}{n^2-1}$ e $-\dfrac{1}{n^2}$, respectivamente.

3. Aplicando L'Hôpital, temos

   $$
   \lim_{n\to\infty} \ln a_n = \lim_{n\to\infty} \frac{-\dfrac{2}{n^2-1}}{-\dfrac{1}{n^2}} = \lim_{n\to\infty} \frac{2n^2}{n^2-1}.
   $$

4. A expressão obtida é do tipo $\dfrac{\infty}{\infty}$, então aplicamos L'Hôpital novamente:

   $$
   \lim_{n\to\infty} \frac{2n^2}{n^2-1} = \lim_{n\to\infty} \frac{4n}{2n} = \lim_{n\to\infty} 2 = 2.
   $$

5. Logo, $\displaystyle\lim_{n\to\infty} \ln a_n = 2$. Como a exponencial é a inversa de $\ln$, segue que

   $$
   \lim_{n\to\infty} a_n = e^2.
   $$

:::result{kind="converge"}
$\displaystyle \lim_{n\to\infty}\left(\frac{n+1}{n-1}\right)^n = e^2$, logo a sequência converge para $e^2$.
:::
::::

## 6. Limites notáveis {#notaveis}

Com certa frequência aparecem os limites a seguir, que podem ser úteis na resolução de muitos problemas.

:::formula[Limites notáveis de sequências]
1. $\displaystyle\lim_{n\to\infty} \frac{\ln n}{n} = 0$;

2. $\displaystyle\lim_{n\to\infty} \sqrt[n]{n} = 1$;

3. $\displaystyle\lim_{n\to\infty} x^{1/n} = 1$, com $x > 0$;

4. $\displaystyle\lim_{n\to\infty} x^n = 0$, com $|x| < 1$;

5. $\displaystyle\lim_{n\to\infty} \left(1 + \frac{x}{n}\right)^n = e^x$, com $x \in \mathbb{R}$;

6. $\displaystyle\lim_{n\to\infty} \frac{x^n}{n!} = 0$, com $x \in \mathbb{R}$.
:::

## 7. Referências {#referencias}

- ANTON, Howard. *Cálculo*, volume 1, 10 ed. Porto Alegre: Bookman, 2014.
- LEITHOLD, Louis. *O Cálculo com Geometria Analítica*, 3ª ed. São Paulo: Harbra, 1994.
- SWOKOWSKI, Earl William. *Cálculo com Geometria Analítica*, 2ª ed. São Paulo: Makron Books, 1994.
- THOMAS, George B. *Cálculo*, volume 1, 11 ed. São Paulo: Pearson, 2009.

:::cheat

#### Sequência

$$
s : \mathbb{N} \to \mathbb{R}, \qquad n \mapsto s(n) = a_n
$$

Notação: $(a_n)_{n\in\mathbb{N}}$ ou $(a_n)$, com $(a_n) = a_1, a_2, a_3, \ldots$

#### Monotonia

- Crescente: $a_n < a_{n+1}$.
- Decrescente: $a_n > a_{n+1}$.
- Não decrescente: $a_n \le a_{n+1}$.
- Alternada: nem crescente nem decrescente.

#### Recorrência

Conhecemos $a_1$ e uma regra $a_{n+1} = f(a_n)$. Exemplo: $a_1 = 3$, $a_{n+1} = 2a_n$ gera $a_n = 3 \cdot 2^{n-1}$.

#### Limite de uma sequência

$$
\lim_{n\to\infty} a_n = L \iff \text{dado } \varepsilon > 0, \text{ existe } n_0 \text{ tal que } |a_n - L| < \varepsilon \text{ para todo } n \ge n_0.
$$

#### Divergência

Diverge quando não existe $L$ real que cumpra a definição, ou quando $\lim_{n\to\infty} a_n = \pm\infty$.

#### Proposição (função → sequência)

$$
\lim_{x\to\infty} f(x) = L \Rightarrow \lim_{n\to\infty} f(n) = L, \qquad \lim_{x\to\infty} f(x) = \pm\infty \Rightarrow \lim_{n\to\infty} f(n) = \pm\infty
$$

#### Teorema do confronto

Se $a_n \le b_n \le c_n$ e $\lim a_n = \lim c_n = L$, então $\lim b_n = L$. Usado nos Exemplos 12 e 13.

#### Limites notáveis

$\dfrac{\ln n}{n} \to 0$, $\sqrt[n]{n} \to 1$, $x^{1/n} \to 1$ ($x>0$), $x^n \to 0$ ($|x|<1$), $\left(1+\dfrac{x}{n}\right)^n \to e^x$, $\dfrac{x^n}{n!} \to 0$.

:::
