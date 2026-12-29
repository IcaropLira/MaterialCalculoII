---
title: "Aula 13 · Séries numéricas (parte 1)"
number: "13"
summary: "Define série numérica, somas parciais, convergência e divergência, e aplica essas ideias às séries telescópica, harmônica e geométrica, com o teste do n-ésimo termo."
status: "available"
eyebrow: "cálculo ii · slides da aula"
lede: "Antes de perguntar quanto vale uma soma infinita, precisamos saber se ela faz sentido — e é isso que esta aula ensina a decidir."
---

## Uma soma com infinitas parcelas {#ideia kicker="ponto de partida" toc="A ideia"}

Considere a sequência de números reais

$$
(a_n) = \frac{1}{2},\ \frac{1}{4},\ \frac{1}{8},\ \frac{1}{16},\ \frac{1}{32},\ \ldots
$$

A proposta agora é pegar essa sequência infinita e associar a ela a **soma infinita** de seus termos. Essa soma recebe o nome de **série**; neste caso, uma **série numérica**.

Vamos então trabalhar com a soma

$$
S = \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{16} + \frac{1}{32} + \cdots
$$

Duas perguntas aparecem naturalmente:

- Essa soma **converge** ou **diverge**?
- Se converge, para **qual valor**?

Para responder a elas, precisamos de ferramentas matemáticas que permitam detectar quando cada um desses fenômenos acontece. Essas ferramentas são construídas ao longo da aula.

## Exemplo introdutório: quanto vale $\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots$? {#motivador kicker="a estratégia" toc="Exemplo introdutório"}

Antes de qualquer definição formal, os slides atacam a soma $S$ com um truque: multiplicar a soma por uma constante e subtrair os resultados. Veja como fica.

::::example{n="1"}
#### Soma $\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots$

1. Observe que cada termo é uma potência de $\frac{1}{2}$:

   $$
   S = \frac{1}{2} + \frac{1}{2^2} + \frac{1}{2^3} + \frac{1}{2^4} + \frac{1}{2^5} + \cdots = \frac{1}{2} + \frac{1}{2^2} + \cdots + \frac{1}{2^n} + \cdots
   $$

2. Multiplique toda a soma por $\frac{1}{2}$. Cada termo desce uma potência:

   $$
   \frac{1}{2} \cdot S = \frac{1}{2^2} + \frac{1}{2^3} + \frac{1}{2^4} + \frac{1}{2^5} + \cdots + \frac{1}{2^{n+1}} + \cdots
   $$

3. Calcule $S - \frac{1}{2} \cdot S$. Quase todos os termos se cancelam: sobram apenas o primeiro termo de $S$, que é $\frac{1}{2}$, e nada mais.

   $$
   S - \frac{1}{2}\cdot S = \frac{1}{2}
   $$

4. Isole $S$. Como $S - \frac{1}{2}\cdot S$ é o mesmo que $\frac{1}{2}\cdot S$, o passo 3 dá

   $$
   \frac{1}{2}\cdot S = \frac{1}{2} \quad \Rightarrow \quad S = 1
   $$

:::result
A série é convergente e converge para $1$: $\displaystyle \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots = 1$.
:::
::::

:::note[Observação sobre o truque]
O argumento acima é uma ideia de cálculo: ele supõe que a soma tem um valor finito e o encontra. A justificativa rigorosa para dizer que a série converge é a definição formal de convergência, apresentada na próxima seção, e que será usada depois nos exemplos.
:::

## Notação de somatório {#notacao kicker="escrevendo séries" toc="Notação de somatório"}

Escrever todos os termos de uma soma infinita fica pesado. Por isso usamos a letra grega sigma maiúsculo, $\Sigma$, para indicar a soma infinita de números reais. A série do exemplo introdutório pode ser escrita assim:

:::formula[notação de série]
$$
\frac{1}{2} + \frac{1}{2^2} + \frac{1}{2^3} + \cdots + \frac{1}{2^n} + \cdots = \sum_{k=1}^{\infty} \frac{1}{2^k}
$$
:::

:::note[Como ler]
A expressão $\displaystyle\sum_{k=1}^{\infty} \frac{1}{2^k}$ lê-se: *o somatório de $\frac{1}{2^k}$, com $k$ variando de $1$ até infinito*.
:::

## Definições: série, somas parciais e convergência {#definicoes kicker="a linguagem formal" toc="Definições"}

Toda a construção anterior sugere as definições a seguir.

### Série infinita {#def-serie}

:::formula[Definição — série]
Uma **série infinita** é uma expressão da forma

$$
a_1 + a_2 + a_3 + \cdots + a_n + \cdots = \sum_{k=1}^{\infty} a_k
$$

em que cada $a_n$ é um termo da série.
:::

### Soma parcial {#def-soma-parcial}

:::formula[Definição — soma parcial]
Uma **soma parcial** da série $\displaystyle\sum_{k=1}^{\infty} a_k$ é uma soma da forma

$$
S_n = a_1 + a_2 + a_3 + \cdots + a_n = \sum_{k=1}^{n} a_k
$$
:::

### Sequência de somas parciais {#def-sequencia}

:::formula[Definição — sequência de somas parciais]
Uma **sequência de somas parciais** da série $\displaystyle\sum_{k=1}^{\infty} a_k$ é uma sequência da forma

$$
S_1,\ S_2,\ S_3,\ \ldots,\ S_n,\ \ldots
$$

Pela definição anterior, temos:

$$
\begin{aligned}
S_1 &= a_1 \\
S_2 &= a_1 + a_2 \\
S_3 &= a_1 + a_2 + a_3 \\
&\ \ \vdots \\
S_n &= a_1 + a_2 + a_3 + \cdots + a_n \\
&\ \ \vdots
\end{aligned}
$$
:::

:::note[O que decide a convergência]
A série é, na prática, a soma infinita. Quem tem limite (ou não tem) é a **sequência de somas parciais** $(S_n)$. É por isso que as definições de convergência e divergência falam dessa sequência.
:::

### Série convergente {#def-convergente}

:::formula[Definição — série convergente]
Uma série $\displaystyle\sum_{k=1}^{\infty} a_k$ é **convergente** quando sua sequência de somas parciais é convergente, ou seja, quando

$$
\lim_{n\to\infty} S_n = S, \quad \text{para algum } S \in \mathbb{R}.
$$
:::

### Série divergente {#def-divergente}

:::formula[Definição — série divergente]
Uma série $\displaystyle\sum_{k=1}^{\infty} a_k$ é **divergente** quando sua sequência de somas parciais é divergente.
:::

## Série telescópica {#telescopica kicker="exemplo de cálculo" toc="Série telescópica"}

Vamos aplicar as definições a uma série cujas somas parciais podem ser calculadas explicitamente.

::::example{n="2"}
#### Série telescópica $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k(k+1)}$

Seja a série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k(k+1)}$. Determine:

1. $S_1, S_2, S_3, S_4, S_5$ e $S_6$;
2. $S_n$;
3. mostre que a série é convergente e determine sua soma.

**Solução**

**(1)** Calculando as somas parciais uma a uma:

$$
S_1 = \frac{1}{1\cdot(1+1)} = \frac{1}{2}
$$

$$
S_2 = \frac{1}{1\cdot 2} + \frac{1}{2\cdot 3} = \frac{1}{2} + \frac{1}{6} = \frac{2}{3}
$$

$$
S_3 = \frac{2}{3} + \frac{1}{3\cdot 4} = \frac{2}{3} + \frac{1}{12} = \frac{3}{4}
$$

$$
S_4 = \frac{3}{4} + \frac{1}{4\cdot 5} = \frac{3}{4} + \frac{1}{20} = \frac{4}{5}
$$

$$
S_5 = \frac{4}{5} + \frac{1}{5\cdot 6} = \frac{4}{5} + \frac{1}{30} = \frac{5}{6}
$$

$$
S_6 = \frac{5}{6} + \frac{1}{6\cdot 7} = \frac{5}{6} + \frac{1}{42} = \frac{6}{7}
$$

Repare no padrão: os numeradores e denominadores andam de um em um.

**(2)** Para obter $S_n$ em geral, decompomos cada termo em frações parciais. Como

$$
\frac{1}{n(n+1)} = \frac{1}{n} - \frac{1}{n+1}
$$

(basta somar $\frac{1}{n} - \frac{1}{n+1}$ com denominador comum $n(n+1)$ para conferir), a soma parcial fica

$$
S_n = \left(1 - \frac{1}{2}\right) + \left(\frac{1}{2} - \frac{1}{3}\right) + \left(\frac{1}{3} - \frac{1}{4}\right) + \cdots + \left(\frac{1}{n} - \frac{1}{n+1}\right)
$$

Os termos intermediários se cancelam de um parêntese para o outro. Sobram apenas o primeiro $1$ e o último $-\frac{1}{n+1}$:

$$
S_n = 1 - \frac{1}{n+1} = \frac{n}{n+1}
$$

**(3)** Por fim, calculamos o limite:

$$
\lim_{n\to\infty} S_n = \lim_{n\to\infty} \frac{n}{n+1} = 1
$$

Como a sequência de somas parciais converge para $1$, a série é convergente e sua soma é $1$.

:::result
A série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k(k+1)}$ é convergente e sua soma é $S = 1$.
:::
::::

:::note[Por que "telescópica"]
Em uma série telescópica, os termos intermediários se anulam ao longo da soma, como os tubos de um telescópio que se encaixam uns nos outros. Por isso só sobram o início e o fim.
:::

## Série harmônica {#harmonica kicker="exemplo de divergência" toc="Série harmônica"}

A série harmônica é a série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k}$. Ela parece ter termos cada vez menores, mas veja o que acontece com a soma.

::::example{n="3"}
#### Série harmônica $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k}$

Dada a série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k}$, determine:

1. $S_1, S_2, S_3, S_4, S_5$ e $S_6$;
2. mostre que a série é divergente.

**Solução**

**(1)** Calculando as somas parciais:

$$
S_1 = \frac{1}{1} = 1
$$

$$
S_2 = 1 + \frac{1}{2} = \frac{3}{2}
$$

$$
S_3 = \frac{3}{2} + \frac{1}{3} = \frac{11}{6}
$$

$$
S_4 = \frac{11}{6} + \frac{1}{4} = \frac{25}{12}
$$

$$
S_5 = \frac{25}{12} + \frac{1}{5} = \frac{137}{60}
$$

$$
S_6 = \frac{137}{60} + \frac{1}{6} = \frac{147}{60}
$$

(Os slides escrevem $S_6 = \frac{147}{60}$, que é o mesmo número que $\frac{49}{20}$ quando simplificado.)

**(2)** Para mostrar que a série harmônica diverge, agrupe os termos da seguinte forma:

$$
S = 1 + \frac{1}{2} + \left(\frac{1}{3} + \frac{1}{4}\right) + \left(\frac{1}{5} + \frac{1}{6} + \frac{1}{7} + \frac{1}{8}\right) + \left(\frac{1}{9} + \cdots + \frac{1}{16}\right) + \left(\frac{1}{17} + \cdots + \frac{1}{32}\right) + \cdots
$$

Cada grupo tem o dobro de termos do grupo anterior. Agora, perceba o seguinte: em cada parêntese, todo termo é maior ou igual ao último termo daquele parêntese. Assim, trocamos cada termo pelo menor deles:

- no grupo $\left(\frac{1}{3} + \frac{1}{4}\right)$, há $2$ termos, todos maiores que $\frac{1}{4}$, então a soma é maior que $2 \cdot \frac{1}{4} = \frac{1}{2}$;
- no grupo $\left(\frac{1}{5} + \cdots + \frac{1}{8}\right)$, há $4$ termos, todos maiores que $\frac{1}{8}$, então a soma é maior que $4 \cdot \frac{1}{8} = \frac{1}{2}$;
- e assim por diante: cada grupo tem soma maior que $\frac{1}{2}$.

Portanto,

$$
S > 1 + \frac{1}{2} + \frac{2}{4} + \frac{4}{8} + \frac{8}{16} + \cdots = 1 + \frac{1}{2} + \frac{1}{2} + \frac{1}{2} + \cdots = \infty
$$

Somamos infinitas parcelas de $\frac{1}{2}$, então a soma cresce sem limite.

:::result{kind="diverge"}
A série harmônica $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k}$ é **divergente**.
:::
::::

:::warn[Atenção]
A série harmônica diverge mesmo com termos $\frac{1}{k}$ que tendem a zero. Ou seja, ter termo geral indo para zero **não garante** convergência. Esse ponto volta na seção sobre o teste do $n$-ésimo termo.
:::

## Série geométrica {#geometrica kicker="resultado geral" toc="Série geométrica"}

A série geométrica é a série cujos termos são obtidos multiplicando o anterior por uma constante fixa. O resultado a seguir decide quando ela converge.

:::formula[Proposição — série geométrica]
Seja $a \neq 0$. A série geométrica

$$
a + ar + ar^2 + ar^3 + \cdots + ar^n + \cdots
$$

é tal que:

1. converge para $S = \dfrac{a}{1-r}$ se $|r| < 1$;
2. diverge se $|r| \geq 1$.
:::

Vamos demonstrar esse resultado usando a mesma ideia da primeira série tratada nesta aula.

**Demonstração.** Tome a $n$-ésima soma parcial da série geométrica:

$$
S_n = a + ar + ar^2 + ar^3 + \cdots + ar^n
$$

1. Multiplique $S_n$ por $r$:

   $$
   r\cdot S_n = ar + ar^2 + ar^3 + \cdots + ar^n + ar^{n+1}
   $$

2. Subtraia $r\cdot S_n$ de $S_n$. Todos os termos de $ar$ até $ar^n$ se cancelam, e sobram apenas o primeiro termo de $S_n$ e o último termo de $r\cdot S_n$:

   $$
   S_n - r\cdot S_n = a - ar^{n+1}
   $$

3. Coloque $S_n$ e $a$ em evidência. Como $S_n - r S_n = S_n(1-r)$, obtemos

   $$
   S_n (1-r) = a\left(1 - r^{n+1}\right) \quad \Rightarrow \quad S_n = \frac{a\left(1 - r^{n+1}\right)}{1-r}
   $$

4. Agora, analise o limite de $S_n$:
   - se $|r| < 1$, então $\lim_{n\to\infty} r^{n+1} = 0$, e portanto $\displaystyle S = \lim_{n\to\infty} S_n = \frac{a}{1-r}$. A série converge;
   - se $|r| \geq 1$, então $r^{n+1}$ não tende a zero, e a série diverge.

Concluímos o resultado. $\blacksquare$

:::warn[Cuidado com a demonstração nos casos $r = 1$ e $r = -1$]
O slide afirma que, para $|r| \geq 1$, vale $\lim_{n\to\infty} r^{n+1} = \infty$. Isso é verdade para $r > 1$, mas não para os dois casos de borda. Esta é uma complementação do material, e não consta no slide:

- para $r = 1$, a fórmula de $S_n$ acima não se aplica (há divisão por $1 - r = 0$). Mas $S_n = (n+1)a$, que cresce sem limite, então a série diverge;
- para $r = -1$, $r^{n+1}$ alterna entre $-1$ e $1$ e não tem limite. Assim $S_n$ alterna entre $a$ e $0$ e também não converge. A série diverge.

Em qualquer caso, a conclusão "diverge se $|r| \geq 1$" está correta.
:::

:::note[Atenção ao primeiro termo]
A fórmula $\dfrac{a}{1-r}$ só vale quando a série começa exatamente em $a$ (o termo com expoente $0$ em $r$). Se a série começa em outro índice, a soma muda, e é preciso ajustar o cálculo.
:::

### Exemplo: a dízima $0{,}6 + 0{,}06 + 0{,}006 + \cdots$ {#decimal}

A soma de uma dízima periódica simples pode ser vista como uma série geométrica.

::::example{n="4"}
#### A dízima $0{,}6 + 0{,}06 + 0{,}006 + \cdots$

Mostre que a série

$$
S = 0{,}6 + 0{,}06 + 0{,}006 + \cdots + \frac{6}{10^n} + \cdots
$$

é convergente e determine sua soma.

**Solução**

1. Escreva cada parcela como fração com potência de $10$ no denominador:

   $$
   S = \frac{6}{10} + \frac{6}{10^2} + \frac{6}{10^3} + \cdots + \frac{6}{10^n} + \cdots
   $$

2. Essa é uma série geométrica com $a = \dfrac{6}{10}$ e $r = \dfrac{1}{10}$.

3. Como $|r| = \dfrac{1}{10} < 1$, pela proposição anterior a série é convergente.

4. Para determinar a soma, aplique $S = \dfrac{a}{1-r}$:

   $$
   S = \frac{6/10}{1 - (1/10)} = \frac{6/10}{9/10} = \frac{6}{10}\cdot\frac{10}{9} = \frac{6}{9}
   $$

   O slide indica que $\frac{6}{9}$ é o mesmo que $0{,}666\ldots$

:::result
A série é convergente e sua soma é $\displaystyle S = \frac{6}{9} = \frac{2}{3} = 0{,}666\ldots$
:::
::::

## Exercícios propostos {#exercicios kicker="pratique" toc="Exercícios"}

Os slides propõem os exercícios abaixo. As respostas indicadas em cada caixa não constam nos slides: foram calculadas para conferência, usando a proposição da série geométrica.

### Exercício 1 {#ex1}

Mostre que a série

$$
S = 3 + \frac{3}{4} + \cdots + \frac{3}{4^{n-1}} + \cdots
$$

é convergente e determine sua soma.

:::result
Aqui $a = 3$ e $r = \dfrac{1}{4}$. Como $|r| < 1$, a série converge, e sua soma é $\displaystyle S = \frac{3}{1 - \frac{1}{4}} = \frac{3}{\frac{3}{4}} = 4$.
:::

### Exercício 2 {#ex2}

Verifique se a série

$$
S = 3 + \frac{3}{(-4)} + \cdots + \frac{3}{(-4)^{n-1}} + \cdots
$$

é convergente ou divergente. Em caso de convergência, determine sua soma.

:::result
Aqui $a = 3$ e $r = -\dfrac{1}{4}$. Como $|r| = \dfrac{1}{4} < 1$, a série converge, e sua soma é $\displaystyle S = \frac{3}{1 - \left(-\frac{1}{4}\right)} = \frac{3}{\frac{5}{4}} = \frac{12}{5} = 2{,}4$.
:::

## Testes de convergência pelo termo geral {#termo-geral kicker="ferramentas" toc="Teste do n-ésimo termo"}

Calcular $S_n$ nem sempre é possível. Os resultados a seguir permitem, muitas vezes, decidir a convergência olhando apenas para o termo $a_k$.

:::formula[Proposição — convergência implica termo tendendo a zero]
Se uma série $\displaystyle\sum_{k=1}^{\infty} a_k$ é convergente, então

$$
\lim_{k\to\infty} a_k = 0
$$
:::

:::note[Por que isso vale (complemento, não consta no slide)]
Sejam $S_k$ as somas parciais, com $\lim_{k\to\infty} S_k = S$. Como $a_k = S_k - S_{k-1}$, e também $S_{k-1} \to S$, temos $\lim_{k\to\infty} a_k = S - S = 0$.
:::

:::formula[Teste do $n$-ésimo termo (parte 1)]
Se $\displaystyle\lim_{k\to\infty} a_k \neq 0$, então a série $\displaystyle\sum_{k=1}^{\infty} a_k$ é **divergente**.
:::

:::note[Contrapositiva]
A parte 1 é a contrapositiva da proposição anterior: se a série convergisse, o termo teria que ir para zero. Então, se o termo não vai para zero, a série não pode convergir.
:::

:::formula[Teste do $n$-ésimo termo (parte 2)]
Se $\displaystyle\lim_{k\to\infty} a_k = 0$, então **não se pode concluir** se a série $\displaystyle\sum_{k=1}^{\infty} a_k$ é convergente ou divergente.
:::

:::warn[Atenção]
Termo indo a zero é condição necessária para convergência, mas não é suficiente. A série harmônica do exemplo 3 tem $\lim_{k\to\infty} \frac{1}{k} = 0$ e mesmo assim diverge. Por isso a parte 2 não permite concluir nada.
:::

### Exercício 3 {#ex3}

Exiba um exemplo de uma série com $\displaystyle\lim_{k\to\infty} a_k = 0$, mas que seja divergente.

:::result
A série harmônica $\displaystyle\sum_{k=1}^{\infty} \frac{1}{k}$ serve: $\lim_{k\to\infty}\frac{1}{k} = 0$, e a série diverge, como mostrado no exemplo 3.
:::

## Referências {#referencias kicker="para aprofundar" toc="Referências"}

- ANTON, Howard. *Cálculo*, volume 1, 10. ed. Porto Alegre: Bookman, 2014.
- LEITHOLD, Louis. *O Cálculo com Geometria Analítica*, 3. ed. São Paulo: Editora Harbra, 1994.
- SWOKOWSKI, Earl William. *Cálculo com Geometria Analítica*, 2. ed. São Paulo: Makron Books, 1994.
- THOMAS, George B. *Cálculo*, volume 1, 11. ed. São Paulo: Pearson, 2009.

## Resumo em um relance {#resumo kicker="para revisar rápido" toc="Resumo rápido"}

::::cheat
#### série e somas parciais

$$
\sum_{k=1}^{\infty} a_k \qquad S_n = \sum_{k=1}^{n} a_k
$$

#### convergência e divergência

Converge se $\lim_{n\to\infty} S_n = S \in \mathbb{R}$. Diverge se a sequência $(S_n)$ diverge.

#### série geométrica ($a \neq 0$)

$a + ar + ar^2 + \cdots$ converge para $\dfrac{a}{1-r}$ se $|r| < 1$, e diverge se $|r| \geq 1$.

#### telescópica

$\dfrac{1}{k(k+1)} = \dfrac{1}{k} - \dfrac{1}{k+1}$, com $S_n = \dfrac{n}{n+1}$ e soma $1$.

#### harmônica

$\displaystyle\sum_{k=1}^{\infty} \frac{1}{k}$ diverge, mesmo com $\frac{1}{k} \to 0$.

#### termo geral

Se $\sum a_k$ converge, então $a_k \to 0$. Se $a_k \not\to 0$, a série diverge. Se $a_k \to 0$, nada se conclui.
::::
