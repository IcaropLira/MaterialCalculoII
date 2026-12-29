---
title: "Aula 16 · Séries de Funções (Parte 1)"
number: "16"
summary: "Séries de potências centradas em 0 e em c, cálculo do raio e do intervalo de convergência pelo teste da razão, representação de funções por séries (geométrica, derivação e integração termo a termo) e nove exemplos resolvidos."
status: "available"
eyebrow: "cálculo ii · slides da aula"
lede: "Venha descobrir como uma série de potências pode funcionar como uma função, começando pelo teste da razão que decide para quais valores de x ela converge."
---

## 1. Séries de potências e raio de convergência {#definicao}

### Definição de série de potências {#def-potencia}

:::formula[Série de potências em x]
Seja $x$ uma variável real. Uma **série de potências de $x$** é uma série da forma

$$
\sum_{k=0}^{\infty} a_k x^k = a_0 + a_1 x + a_2 x^2 + \cdots + a_k x^k + \cdots
$$

em que cada $a_k$, com $k \in \mathbb{N} \cup \{0\}$, é um número real.
:::

A pergunta central é: para quais valores de $x$ essa soma faz sentido, ou seja, a série converge? O teste da razão responde a essa pergunta com muita eficiência, porque os termos têm a forma $a_k x^k$ e a razão entre termos consecutivos fica simples.

### Exemplo 1: para quais $x > 0$ a série converge? {#ex1}

::::example{n="1"}
#### Série com coeficientes $k/5^k$

Determine os valores de $x > 0$ para os quais a série

$$
1 + \frac{1}{5}x + \frac{2}{5^2}x^2 + \cdots + \frac{k}{5^k}x^k + \cdots
$$

é convergente.

1. Identificamos o termo geral e o próximo termo. Como $a_k = \dfrac{k}{5^k}x^k$, temos

   $$
   a_{k+1} = \frac{k+1}{5^{k+1}}\,x^{k+1}
   $$

2. Aplicamos o teste da razão e simplificamos a fração:

   $$
   \frac{a_{k+1}}{a_k} = \frac{(k+1)\,x^{k+1}/5^{k+1}}{k\,x^k/5^k} = \frac{k+1}{k}\cdot\frac{x}{5}
   $$

3. Calculamos o limite quando $k \to \infty$. Como $\dfrac{k+1}{k} \to 1$, obtemos

   $$
   L = \lim_{k\to\infty} \frac{a_{k+1}}{a_k} = \frac{x}{5}
   $$

4. Pelo teste da razão, a série converge quando $L < 1$, isto é, $\dfrac{x}{5} < 1$, ou seja, $x < 5$. Com a restrição $x > 0$, isso dá $0 < x < 5$.

:::result
A série é convergente para $x \in (0, 5)$.
:::
::::

:::note[Observação: o caso $L = 1$]
Para $L = 1$, ou seja, $x = 5$, a série é claramente divergente. Nesse caso o termo geral vira $a_k = \dfrac{k}{5^k}\cdot 5^k = k$, e a soma fica da forma

$$
S = 1 + 1 + 2 + 3 + \cdots + k + \cdots
$$

cujos termos não tendem a zero. Por isso a série diverge.
:::

## 2. Outros exemplos de convergência {#exemplos-convergencia}

### Exemplo 2: a série com $1/k!$ {#ex2}

::::example{n="2"}
#### Série com coeficientes $1/k!$

Determine todos os valores de $x \in \mathbb{R}$ para os quais a série

$$
1 + \frac{1}{1!}x + \frac{1}{2!}x^2 + \cdots + \frac{1}{k!}x^k + \cdots
$$

é convergente.

1. Escrevemos os termos consecutivos: $a_k = \dfrac{1}{k!}x^k$ e $a_{k+1} = \dfrac{1}{(k+1)!}x^{k+1}$.

2. Aplicamos o teste da razão. Usando $(k+1)! = (k+1)\cdot k!$, a razão simplifica para

   $$
   \frac{a_{k+1}}{a_k} = \frac{x^{k+1}/(k+1)!}{x^k/k!} = \frac{x^{k+1}\cdot k!}{(k+1)!\cdot x^k} = \frac{x}{k+1}
   $$

3. Tomamos o limite:

   $$
   L = \lim_{k\to\infty} \frac{x}{k+1} = 0
   $$

4. Como $0 < 1$ para qualquer $x$ real, a série converge pelo teste da razão, não importa o valor de $x$.

:::result
A série é convergente para todo $x \in \mathbb{R}$.
:::
::::

### Exemplo 3: a série com $k!\,x^k$ {#ex3}

::::example{n="3"}
#### Série com coeficientes $k!$

Determine o raio de convergência da série

$$
\sum_{k=0}^{\infty} k!\,x^k .
$$

1. Escrevemos os termos consecutivos: $a_k = k!\,x^k$ e $a_{k+1} = (k+1)!\,x^{k+1}$.

2. Aplicamos o teste da razão:

   $$
   \frac{a_{k+1}}{a_k} = \frac{(k+1)!\,x^{k+1}}{k!\,x^k} = (k+1)\,x
   $$

3. Tomamos o limite:

   $$
   L = \lim_{k\to\infty} (k+1)\,x = \infty \qquad (x \neq 0)
   $$

4. Como $L = \infty > 1$, a série diverge para todo $x \neq 0$.

:::result
A série diverge para todo $x \neq 0$. O slide conclui que ela é divergente "qualquer que seja $x \in \mathbb{R}$", o que vale apenas para $x \neq 0$; veja o aviso abaixo.
:::
::::

:::warn[Atenção: o caso $x = 0$]
Para $x = 0$, todos os termos com $k \ge 1$ se anulam e a soma se reduz a $1$, que é convergente. Por isso o conjunto de convergência é $\{0\}$ e o raio de convergência é $0$. A conclusão "divergente para todo $x \in \mathbb{R}$" do slide deve ser lida como "divergente para todo $x \neq 0$".
:::

:::note[Raio de convergência]
Em algumas literaturas, o conjunto dos valores de $x$ para os quais a série converge é chamado de **raio de convergência**, ou então **intervalo de convergência**. Desse modo, os exemplos anteriores poderiam ser enunciados assim: "Determine o raio de convergência da série...".
:::

## 3. Séries de potências centradas em $c$ {#centrada}

### Definição de série de potências em $x - c$ {#def-centrada}

:::formula[Série de potências em $x - c$]
Seja $c \in \mathbb{R}$ e $x$ uma variável real. Uma **série de potências de $x - c$** é uma série da forma

$$
\sum_{k=0}^{\infty} a_k (x-c)^k = a_0 + a_1 (x-c) + a_2 (x-c)^2 + \cdots + a_k (x-c)^k + \cdots
$$

em que cada $a_k$, com $k \in \mathbb{N} \cup \{0\}$, é um número real.
:::

### Exemplo 4: intervalo de convergência centrado em 3 {#ex4}

::::example{n="4"}
#### Série centrada em $x = 3$

Determine o intervalo de convergência da série

$$
1 - \frac{1}{2}(x-3) + \frac{1}{3}(x-3)^2 - \frac{1}{4}(x-3)^3 + \cdots + (-1)^k \frac{1}{k+1}(x-3)^k + \cdots
$$

1. Identificamos o termo geral: $a_k(x-3)^k$ com $a_k = \dfrac{(-1)^k}{k+1}$. Assim,

   $$
   a_{k+1}(x-3)^{k+1} = \frac{(-1)^{k+1}}{k+2}(x-3)^{k+1}
   $$

2. Aplicamos o teste da razão. A razão entre termos consecutivos é

   $$
   \frac{a_{k+1}}{a_k} = -\,\frac{(x-3)^{k+1}/(k+2)}{(x-3)^k/(k+1)} = -\,\frac{k+1}{k+2}\,(x-3)
   $$

3. Tomamos o limite. Como $\dfrac{k+1}{k+2} \to 1$, temos

   $$
   L = \lim_{k\to\infty} \frac{a_{k+1}}{a_k} = -(x-3) = 3 - x
   $$

4. A série converge quando $L < 1$, isto é, $|3 - x| < 1$, o que dá $2 < x < 4$. Esse é o intervalo aberto de convergência, com centro $3$ e raio $1$.

5. Verificamos os extremos, porque o teste da razão não decide sobre eles:

   - Para $x = 2$, temos $x - 3 = -1$ e a série vira $\displaystyle\sum_{k\ge 0} \frac{(-1)^k(-1)^k}{k+1} = \sum_{k\ge 0}\frac{1}{k+1}$, a série harmônica, que **diverge**.
   - Para $x = 4$, temos $x - 3 = 1$ e a série vira $\displaystyle\sum_{k\ge 0} \frac{(-1)^k}{k+1}$, uma série alternada cujos termos decrescem para zero, que **converge** pelo critério de Leibniz.

:::result
O intervalo de convergência é $(2, 4]$, com raio de convergência $1$.
:::
::::

:::warn[Correção do slide no Exemplo 4]
O slide escreve "$3 - x < 1 \Rightarrow x > 2$" e conclui que o raio de convergência é $(2, \infty)$. Esse passo está errado, porque a condição do teste da razão é $|3 - x| < 1$, e não apenas $3 - x < 1$. A condição correta dá $2 < x < 4$. Além disso, o slide não verifica os extremos. Com a verificação feita acima, o intervalo de convergência é $(2, 4]$. O valor $x = 2$ fica de fora porque a série diverge ali.
:::

## 4. Representação de funções por séries de potências {#representacao}

:::note[Ideia central]
Nos exemplos anteriores vimos que as séries de potências têm um certo raio de convergência, ou seja, um intervalo em que a série dada converge. Seguindo essa ideia, cada série de potências define uma função $f(x)$ cujo domínio é, precisamente, seu raio de convergência. Agora vamos trabalhar nessa direção: dada a série, descobrir a função, e dada a função, encontrar sua série.
:::

:::warn[Cuidado com o domínio]
A frase "o domínio é, precisamente, o raio de convergência" exige cuidado com os extremos. O domínio é o intervalo de convergência completo, que pode incluir ou não as extremidades. No Exemplo 4 o domínio é $(2, 4]$, e não o intervalo aberto $(2, 4)$.
:::

### Exemplo 5: a série geométrica $1 - x + x^2 - \cdots$ {#ex5}

::::example{n="5"}
#### Determinando $f(x)$ a partir da série

Determine a função $f(x)$ cuja representação em séries de potências é

$$
1 - x + x^2 - x^3 + \cdots + (-1)^k x^k + \cdots,
$$

em que $x \in (-1, 1)$.

1. Reconhecemos uma série geométrica $\sum a\,r^k$ com primeiro termo $a = 1$ e razão $r = -x$.

2. Uma série geométrica converge quando $|r| < 1$, isto é, $|x| < 1$, e nesse caso sua soma é

   $$
   S = \frac{a}{1 - r}
   $$

3. Substituímos $a = 1$ e $r = -x$:

   $$
   S = \frac{1}{1 - (-x)} = \frac{1}{1 + x}
   $$

:::result
$$
f(x) = \frac{1}{1+x} = 1 - x + x^2 - x^3 + \cdots + (-1)^k x^k + \cdots, \qquad -1 < x < 1
$$
:::
::::

:::note[Extremos]
Nos extremos $x = \pm 1$ os termos $(-1)^k x^k$ têm módulo $1$ e não tendem a zero. Logo, a série diverge nos dois extremos, e o intervalo de representação é $(-1, 1)$.
:::

### Proposição: derivação termo a termo {#prop-derivada}

:::formula[Derivada de uma série de potências]
Seja $\sum_{k=0}^{\infty} a_k x^k$ uma série de potências cujo raio de convergência é $r > 0$, e seja $f(x)$ definida por

$$
f(x) = \sum_{k=0}^{\infty} a_k x^k = a_0 + a_1 x + a_2 x^2 + \cdots + a_k x^k + \cdots
$$

qualquer que seja $x$ no raio de convergência. Se $-r < x < r$, então

$$
f'(x) = a_1 + 2a_2 x + 3a_3 x^2 + \cdots + k a_k x^{k-1} + \cdots = \sum_{k=1}^{\infty} k\,a_k\,x^{k-1}.
$$
:::

### Proposição: integração termo a termo {#prop-integral}

:::formula[Integral de uma série de potências]
Seja $\sum_{k=0}^{\infty} a_k x^k$ uma série de potências cujo raio de convergência é $r > 0$, e seja $f(x)$ definida por

$$
f(x) = \sum_{k=0}^{\infty} a_k x^k = a_0 + a_1 x + a_2 x^2 + \cdots + a_k x^k + \cdots
$$

qualquer que seja $x$ no raio de convergência. Se $-r < x < r$, então

$$
\int_0^x f(t)\,dt = a_0 x + a_1 \frac{x^2}{2} + a_2 \frac{x^3}{3} + \cdots + a_k \frac{x^{k+1}}{k+1} + \cdots = \sum_{k=0}^{\infty} a_k \frac{x^{k+1}}{k+1}.
$$
:::

:::note[Como usar as duas proposições]
Derivar ou integrar termo a termo não muda o raio de convergência. Essa é a ferramenta que permite obter novas séries a partir de uma série conhecida, como a geométrica. Nos exemplos a seguir, derivamos e integramos a série geométrica para chegar a outras funções.
:::

### Exemplo 6: derivando a série geométrica {#ex6}

::::example{n="6"}
#### Representação de $g(x) = \dfrac{1}{(1+x)^2}$

Use a representação em séries de potências da função $f(x) = \dfrac{1}{1+x}$ para obter uma representação por séries de potências da função

$$
g(x) = \frac{1}{(1+x)^2}, \qquad \text{com } -1 < x < 1.
$$

1. Partimos da representação conhecida:

   $$
   \frac{1}{1+x} = 1 - x + x^2 - x^3 + \cdots + (-1)^k x^k + \cdots
   $$

2. Derivamos os dois lados. Do lado esquerdo, $\dfrac{d}{dx}\dfrac{1}{1+x} = -\dfrac{1}{(1+x)^2}$. Do lado direito, derivamos termo a termo:

   $$
   -\frac{1}{(1+x)^2} = -1 + 2x - 3x^2 + \cdots + (-1)^k k\,x^{k-1} + \cdots
   $$

3. Multiplicamos ambos os membros por $(-1)$:

   $$
   \frac{1}{(1+x)^2} = 1 - 2x + 3x^2 + \cdots + (-1)^{k+1} k\,x^{k-1} + \cdots
   $$

:::result
$$
g(x) = \frac{1}{(1+x)^2} = 1 - 2x + 3x^2 + \cdots + (-1)^{k+1} k\,x^{k-1} + \cdots, \qquad -1 < x < 1
$$
:::
::::

### Exemplo 7: integrando a série geométrica para obter $\ln(1+x)$ {#ex7}

::::example{n="7"}
#### Representação de $\ln(1+x)$

Determine a representação em séries de potências da função $f(x) = \ln(1+x)$ com $-1 < x < 1$.

1. Escrevemos o logaritmo como integral. Como $\ln 1 = 0$ e $\dfrac{d}{dx}\ln(1+x) = \dfrac{1}{1+x}$, temos

   $$
   \ln(1+x) = \int_0^x \frac{1}{1+t}\,dt
   $$

2. Substituímos $\dfrac{1}{1+t}$ pela sua série geométrica:

   $$
   \ln(1+x) = \int_0^x \left(1 - t + t^2 - t^3 + \cdots + (-1)^k t^k + \cdots\right) dt
   $$

3. Integramos termo a termo:

   $$
   \ln(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \cdots + (-1)^k \frac{x^{k+1}}{k+1} + \cdots
   $$

:::result
$$
\ln(1+x) = \sum_{k=0}^{\infty} (-1)^k \frac{x^{k+1}}{k+1} = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots, \qquad -1 < x < 1
$$
:::
::::

:::note[Extremos do exemplo 7]
A série acima converge também em $x = 1$, onde vira $\sum (-1)^k/(k+1)$, uma série alternada convergente cuja soma é $\ln 2$. Em $x = -1$ a série diverge, pois vira a série harmônica. O slide enuncia o intervalo como $-1 < x < 1$, que é correto como intervalo aberto, mas a igualdade também vale em $x = 1$.
:::

### Exemplo 8: a primeira representação de $\arctan x$ {#ex8}

::::example{n="8"}
#### $\arctan x$ por integração de $\dfrac{1}{1+t^2}$

Determine a representação em séries de potências da função $f(x) = \arctan x$.

1. Escrevemos $\arctan x$ como integral. Como $\arctan 0 = 0$ e $\dfrac{d}{dx}\arctan x = \dfrac{1}{1+x^2}$, temos

   $$
   \arctan x = \int_0^x \frac{1}{1+t^2}\,dt
   $$

2. Substituímos $\dfrac{1}{1+t^2}$ pela sua série. O slide escreve, nesta etapa, a série $1 - 2t + 3t^2 + \cdots + (-1)^{k+1} k\,t^{k-1} + \cdots$. Essa série é a de $\dfrac{1}{(1+t)^2}$, e não a de $\dfrac{1}{1+t^2}$. A série correta é a do Exemplo 9, $1 - t^2 + t^4 - t^6 + \cdots$.

3. Com a série correta, integramos termo a termo:

   $$
   \arctan x = \int_0^x \left(1 - t^2 + t^4 - t^6 + \cdots\right) dt = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots
   $$

:::result
$$
\arctan x = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots, \qquad |x| < 1
$$
O slide traz o resultado $x - x^2 + x^3 + \cdots$, que está errado. A forma correta aparece no Exemplo 9.
:::
::::

:::warn[Correção do slide: a série de $\dfrac{1}{1+t^2}$ não é $1 - 2t + 3t^2 - \cdots$]
A série $1 - 2t + 3t^2 - \cdots$ é a expansão de $\dfrac{1}{(1+t)^2}$, que apareceu no Exemplo 6. A expansão de $\dfrac{1}{1+t^2}$ tem apenas potências pares: $1 - t^2 + t^4 - \cdots$. Por isso o resultado "$x - x^2 + x^3 + \cdots$" do slide está errado, e a forma correta é $x - \dfrac{x^3}{3} + \dfrac{x^5}{5} - \cdots$. Verificamos isso com um cálculo de série de Taylor.
:::

### Exemplo 9: outra representação de $\arctan x$ {#ex9}

::::example{n="9"}
#### $\arctan x$ pela série de $\dfrac{1}{1+x^2}$

Determine uma outra representação em séries de potências da função $f(x) = \arctan x$.

1. Escrevemos novamente $\arctan x$ como integral:

   $$
   \arctan x = \int_0^x \frac{1}{1+t^2}\,dt
   $$

2. Reescrevemos $\dfrac{1}{1+t^2}$ como uma série geométrica, colocando $-t^2$ no lugar da razão:

   $$
   \frac{1}{1+x^2} = \frac{1}{1 - (-x^2)} = 1 - x^2 + x^4 - x^6 + \cdots + (-1)^k x^{2k} + \cdots
   $$

3. Integramos termo a termo:

   $$
   \arctan x = \int_0^x \left(1 - t^2 + t^4 - t^6 + \cdots + (-1)^k t^{2k} + \cdots\right) dt
   $$

4. Calculamos cada integral. Como $\displaystyle\int_0^x t^{2k}\,dt = \frac{x^{2k+1}}{2k+1}$, obtemos

   $$
   \arctan x = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots + (-1)^k \frac{x^{2k+1}}{2k+1} + \cdots
   $$

:::result
$$
\arctan x = \sum_{k=0}^{\infty} (-1)^k \frac{x^{2k+1}}{2k+1} = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots, \qquad -1 < x < 1
$$
:::
::::

:::note[Extremos do exemplo 9]
O raio de convergência é $1$. Em $x = 1$ a série vira $\sum (-1)^k/(2k+1)$, uma série alternada convergente cuja soma é $\pi/4$ (série de Leibniz). Em $x = -1$ ela também converge, pelo mesmo motivo. Logo a representação vale em $[-1, 1]$, e não só no intervalo aberto.
:::

:::note[Observação: a representação nem sempre é única]
Note com isso que a representação de uma função em séries de potências nem sempre é única.
:::

:::warn[Como ler essa observação]
A afirmação do slide vale para séries centradas em pontos diferentes: uma mesma função pode ter várias expansões se mudarmos o centro. Para uma série centrada no mesmo ponto, os coeficientes são determinados pelas derivadas da função nesse ponto ($a_k = f^{(k)}(c)/k!$). Por isso, as duas expansões de $\arctan x$ centradas em $0$, quando calculadas corretamente, coincidem. A diferença que aparece no slide vem do erro do Exemplo 8, e não de uma falta de unicidade.
:::

## Referências {#referencias}

- ANTON, Howard. *Cálculo*, volume 1, 10. ed. Porto Alegre: Bookman, 2014.
- LEITHOLD, Louis. *O Cálculo com Geometria Analítica*, 3. ed. São Paulo: Harbra, 1994.
- SWOKOWSKI, Earl William. *Cálculo com Geometria Analítica*, 2. ed. São Paulo: Makron Books, 1994.
- THOMAS, George B. *Cálculo*, volume 1, 11. ed. São Paulo: Pearson, 2009.

:::cheat
#### definição de série de potências

$$
\sum_{k=0}^{\infty} a_k x^k \qquad\text{e}\qquad \sum_{k=0}^{\infty} a_k (x-c)^k
$$

#### teste da razão para séries de potências

$$
L = \lim_{k\to\infty}\left|\frac{a_{k+1}}{a_k}\right|, \qquad \text{converge se } L<1
$$

Verifique os extremos separadamente, porque o teste não decide sobre eles.

#### raio e intervalo de convergência

Para $|x - c| < r$ a série converge. O intervalo de convergência pode incluir ou não os extremos $c \pm r$.

#### derivação termo a termo

$$
f'(x) = \sum_{k=1}^{\infty} k\,a_k\,x^{k-1}, \qquad -r<x<r
$$

#### integração termo a termo

$$
\int_0^x f(t)\,dt = \sum_{k=0}^{\infty} a_k\frac{x^{k+1}}{k+1}, \qquad -r<x<r
$$

#### séries básicas

$$
\frac{1}{1+x} = \sum_{k\ge 0}(-1)^k x^k, \qquad \frac{1}{1+x^2} = \sum_{k\ge 0}(-1)^k x^{2k}, \qquad -1<x<1
$$

$$
\ln(1+x) = \sum_{k\ge 0}(-1)^k\frac{x^{k+1}}{k+1}, \qquad \arctan x = \sum_{k\ge 0}(-1)^k\frac{x^{2k+1}}{2k+1}, \qquad -1<x<1
$$

#### correções ao slide

O slide tem três erros, corrigidos no texto: o caso $x=0$ no Exemplo 3, o intervalo $(2,4]$ no Exemplo 4 (e não $(2,\infty)$) e a série de $\dfrac{1}{1+t^2}$ no Exemplo 8.
:::
