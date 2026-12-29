---
title: "Aula 15 · Séries numéricas (Parte 3)"
number: "15"
summary: "O teste da comparação no limite, a convergência absoluta e a convergência condicional, com dez exemplos resolvidos dos slides e as correções necessárias em alguns passos."
status: "available"
eyebrow: "cálculo ii · slides da aula"
lede: "Veja como decidir a convergência de uma série comparando-a com outra já conhecida e como distinguir uma série absolutamente convergente de uma apenas condicionalmente convergente — acompanhe cada exemplo passo a passo."
---

## 1. Teste da comparação no limite {#comparacao kicker="primeiro critério desta aula" toc="Teste da comparação no limite"}

Quando uma série de termos positivos parece "com cara" de uma série que já conhecemos, o teste da comparação no limite permite concluir o comportamento da nova série a partir da série conhecida. A ideia é olhar para o quociente dos termos $a_k / b_k$ quando $k$ cresce: se esse quociente tende a um número positivo finito, as duas séries se comportam da mesma forma.

:::formula[Proposição (teste da comparação no limite)]
Suponha que as séries $\displaystyle\sum_{k=1}^{\infty} a_k$ e $\displaystyle\sum_{k=1}^{\infty} b_k$ sejam, ambas, séries de termos positivos. Então:

1. Se $\displaystyle\lim_{k\to\infty}\frac{a_k}{b_k} = c$, em que $c>0$ é um número finito, então ambas as séries são convergentes ou ambas as séries são divergentes;
2. Se $\displaystyle\lim_{k\to\infty}\frac{a_k}{b_k} = 0$, e $\displaystyle\sum_{k=1}^{\infty} b_k$ converge, então $\displaystyle\sum_{k=1}^{\infty} a_k$ também converge;
3. Se $\displaystyle\lim_{k\to\infty}\frac{a_k}{b_k} = \infty$, e $\displaystyle\sum_{k=1}^{\infty} b_k$ diverge, então $\displaystyle\sum_{k=1}^{\infty} a_k$ também diverge.
:::

:::note[Como ler a proposição]
- O teste exige que **as duas séries tenham termos positivos**. Por isso, em séries com termos de sinais alternados, não se pode usar esta proposição diretamente.
- No item (1), o limite precisa ser um número **finito e maior que zero**. Se o limite for $0$ ou $\infty$, use os itens (2) ou (3).
- Os itens (2) e (3) dão conclusões em apenas um sentido: a série $\sum b_k$ convergente "puxa" $\sum a_k$ para a convergência, e a série $\sum b_k$ divergente "puxa" $\sum a_k$ para a divergência.
:::

## 2. Exemplos práticos {#exemplos kicker="prática guiada" toc="Exemplos práticos"}

Os exemplos a seguir seguem o roteiro do slide: escolhemos uma série de comparação $\sum b_k$ conhecida, calculamos $\lim a_k/b_k$ e concluímos pela proposição.

::::example{n="1"}
#### Série com $2^k - 1$ no denominador

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{2^k - 1}$ é convergente ou divergente.

1. Pelo teste da comparação no limite, comparamos com a série $\displaystyle\sum_{k=1}^{\infty} \frac{1}{2^k}$, que é uma série geométrica com primeiro termo $a = \frac12$ e razão $r = \frac12$.

2. Calculamos o limite do quociente:

   $$
   \lim_{k\to\infty}\frac{a_k}{b_k} = \lim_{k\to\infty}\frac{\dfrac{1}{2^k-1}}{\dfrac{1}{2^k}} = \lim_{k\to\infty}\frac{1}{2^k}\cdot(2^k-1)
   $$

3. Simplificamos o produto. Como $\frac{1}{2^k}\cdot(2^k-1) = 1 - \frac{1}{2^k}$, temos:

   $$
   \lim_{k\to\infty}\left(1-\frac{1}{2^k}\right) = 1
   $$

4. Assim, $\lim a_k/b_k = 1 > 0$. Como a série geométrica $\sum \frac{1}{2^k}$ converge, o item (1) da proposição garante que $\sum \frac{1}{2^k-1}$ também converge.

:::result
$\displaystyle\sum_{k=1}^{\infty}\frac{1}{2^k-1}$ é **convergente**.
:::
::::

::::example{n="2"}
#### Série com raiz quadrada no denominador

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} \frac{2k^2+3k}{\sqrt{5+k^5}}$ é convergente ou divergente.

1. Escolhemos a série de comparação $\displaystyle\sum_{k=1}^{\infty} b_k$ com $b_k = \dfrac{2k^2}{\sqrt{k^5}} = \dfrac{2}{\sqrt{k}}$. Essa é uma série-$p$ com $p=\frac12 \le 1$, portanto divergente.

2. Calculamos o limite do quociente, multiplicando por $\sqrt{k}/2$ no numerador e no denominador de $b_k$:

   $$
   \lim_{k\to\infty}\frac{a_k}{b_k} = \lim_{k\to\infty}\frac{2k^2+3k}{\sqrt{5+k^5}}\cdot\frac{\sqrt{k}}{2} = \lim_{k\to\infty}\frac{2k^{5/2}+3k^{3/2}}{2\sqrt{5+k^5}}
   $$

3. Para tirar o limite, dividimos numerador e denominador por $k^{5/2}$. Note que $\sqrt{5+k^5} = k^{5/2}\sqrt{1+\dfrac{5}{k^5}}$ e que $\dfrac{3k^{3/2}}{2k^{5/2}} = \dfrac{3}{2k}$. Então:

   $$
   \lim_{k\to\infty}\frac{2k^{5/2}\left(1+\dfrac{3}{2k}\right)}{2k^{5/2}\sqrt{1+\dfrac{5}{k^5}}} = \lim_{k\to\infty}\frac{1+\dfrac{3}{2k}}{\sqrt{1+\dfrac{5}{k^5}}} = 1
   $$

4. Como $\lim a_k/b_k = 1 > 0$ e $\sum b_k$ diverge, o item (1) indica que $\sum a_k$ também diverge.

:::warn[Correção em relação ao slide]
No slide, o terceiro passo aparece como $\dfrac{3k^{-1/2}}{2}$, o que daria $\dfrac{3}{2\sqrt{k}}$. Porém, a conta correta é $\dfrac{3k^{3/2}}{2k^{5/2}} = \dfrac{3}{2k}$. O resultado do limite ($1$) não muda, mas a expressão intermediária do slide estava errada.
:::

:::result
$\displaystyle\sum_{k=1}^{\infty}\frac{2k^2+3k}{\sqrt{5+k^5}}$ é **divergente**.
:::
::::

::::example{n="3"}
#### Série com logaritmo no numerador

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} \frac{\ln k}{k^{3/2}}$ é convergente ou divergente.

1. O slide compara com a série $\displaystyle\sum_{k=1}^{\infty}\frac{1}{k^{5/2}}$, que é uma série-$p$ com $p=\frac52>1$, portanto convergente.

2. O slide escreve o limite assim:

   $$
   \lim_{k\to\infty}\frac{a_k}{b_k} = \lim_{k\to\infty}\frac{\ln k}{k^{3/2}}\cdot k^{5/2} = \lim_{k\to\infty}\frac{\ln k}{k}
   $$

3. Pela regra de L'Hôpital, $\displaystyle\lim_{k\to\infty}\frac{\ln k}{k} = \lim_{k\to\infty}\frac{1/k}{1} = 0$.

:::warn[Erro no slide: o passo algébrico está errado]
Na passagem $\dfrac{\ln k}{k^{3/2}}\cdot k^{5/2}$, o fator $k^{5/2}/k^{3/2}$ resulta em $k$, e não em $1/k$. Assim, o limite correto é $\displaystyle\lim_{k\to\infty} k\ln k = \infty$. Com essa comparação, o teste **não conclui nada** (o limite é infinito, mas a série de comparação converge). O resultado final do slide (convergente) continua verdadeiro, mas precisa de outra série de comparação. Veja a correção abaixo.
:::

**Correção (com $p = \frac54$).** Usamos $b_k = \dfrac{1}{k^{5/4}}$, série-$p$ com $p=\frac54>1$, portanto convergente:

$$
\lim_{k\to\infty}\frac{a_k}{b_k} = \lim_{k\to\infty}\frac{\ln k}{k^{3/2}}\cdot k^{5/4} = \lim_{k\to\infty}\frac{\ln k}{k^{1/4}}
$$

Por L'Hôpital, $\displaystyle\lim_{k\to\infty}\frac{\ln k}{k^{1/4}} = \lim_{k\to\infty}\frac{1/k}{\tfrac14 k^{-3/4}} = \lim_{k\to\infty}\frac{4}{k^{1/4}} = 0$. Pelo item (2), como $\sum b_k$ converge, $\sum a_k$ também converge.

:::result
$\displaystyle\sum_{k=1}^{\infty}\frac{\ln k}{k^{3/2}}$ é **convergente**.
:::
::::

::::example{n="4"}
#### Série com $k \ln k$ no numerador

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} \frac{1+k\ln k}{k^2+5}$ é convergente ou divergente.

1. O slide começa observando que $a_k = \dfrac{1+k\ln k}{k^2+5}$ e $c_k = \dfrac{k\ln k}{k^2}$ têm comportamentos parecidos para $k$ suficientemente grande. Depois, escreve:

   $$
   c_k = \frac{k\ln k}{k^2} = \frac{\ln k}{k} < \frac{1}{k}\quad(\text{para } k>2)
   $$

2. Em seguida, o slide compara $a_k$ com a série harmônica $\displaystyle\sum_{k=1}^{\infty}\frac1k$ (divergente), calculando:

   $$
   \lim_{k\to\infty}\frac{a_k}{b_k} = \lim_{k\to\infty}\frac{1+k\ln k}{k^2+5}\cdot k = \lim_{k\to\infty}\frac{k+k^2\ln k}{k^2+5}
   $$

3. Escrevendo o numerador e o denominador em função de $k^2$:

   $$
   \lim_{k\to\infty}\frac{k^2\left(\dfrac1k+\ln k\right)}{k^2\left(1+\dfrac{5}{k^2}\right)} = \lim_{k\to\infty}\frac{\dfrac1k+\ln k}{1+\dfrac{5}{k^2}} = \infty
   $$

   pois $\ln k \to \infty$ enquanto o denominador tende a $1$.

4. Como $\lim a_k/b_k = \infty$ e $\sum \frac1k$ diverge, o item (3) indica que $\sum a_k$ também diverge.

:::warn[Atenção à desigualdade do slide]
A desigualdade $\dfrac{\ln k}{k} < \dfrac1k$ **não vale para $k>2$**: ela equivale a $\ln k < 1$, ou seja, $k < e \approx 2{,}72$. Por exemplo, para $k=3$, $\frac{\ln 3}{3}\approx 0{,}366$ é maior que $\frac13\approx 0{,}333$. Essa desigualdade não é usada depois, então a conclusão não muda. Se quiser um limitante válido para todo $k \ge 1$, pode-se usar $\dfrac{\ln k}{k} < \dfrac{1}{\sqrt{k}}$. Também vale que $\lim a_k/c_k = 1$, mas o slide não usa isso.
:::

:::result
$\displaystyle\sum_{k=1}^{\infty}\frac{1+k\ln k}{k^2+5}$ é **divergente**.
:::
::::

## 3. Convergência absoluta {#absoluta kicker="o módulo entra em cena" toc="Convergência absoluta"}

Até aqui, todas as séries tinham termos positivos. Agora, consideramos séries com termos de sinais variados e usamos o módulo dos termos para separar os casos.

:::formula[Definição (convergência absoluta)]
Uma série $\displaystyle\sum_{k=1}^{\infty} a_k$ é dita **absolutamente convergente** quando a série $\displaystyle\sum_{k=1}^{\infty} |a_k|$ é convergente.
:::

:::note[Apoio: convergência absoluta implica convergência]
O slide não enuncia isto explicitamente, mas é um fato útil: toda série absolutamente convergente também é convergente. Portanto, se você mostrar que $\sum |a_k|$ converge, a série original já está resolvida como convergente.
:::

::::example{n="5"}
#### Série alternada com $1/k^2$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} (-1)^k\frac{1}{k^2}$ é absolutamente convergente ou não.

1. Para verificar a convergência absoluta, estudamos a série dos termos em módulo, $\displaystyle\sum_{k=1}^{\infty} |a_k|$. Nesse caso:

   $$
   \sum_{k=1}^{\infty}|a_k| = \sum_{k=1}^{\infty}\frac{1}{k^2} = 1 + \frac{1}{2^2} + \frac{1}{3^2} + \cdots
   $$

2. Essa é uma série-$p$ com $p = 2 > 1$, portanto convergente.

3. Como a série dos módulos converge, a série original é absolutamente convergente.

:::warn[Sinal da expansão no slide]
O slide escreve a expansão como $1 - \frac{1}{2^2} + \frac{1}{3^2} - \cdots$. Com $k=1$, a fórmula $(-1)^k$ daria $-1$ no primeiro termo, então a expansão do slide corresponde a $(-1)^{k-1}$. Isso não afeta a conclusão, porque a convergência absoluta depende só do módulo.
:::

:::result
$\displaystyle\sum_{k=1}^{\infty}(-1)^k\frac{1}{k^2}$ é **absolutamente convergente**.
:::
::::

::::example{n="6"}
#### Série alternada com $(k^2+4)/2^k$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} (-1)^k\frac{k^2+4}{2^k}$ é absolutamente convergente ou não.

1. Para resolver, usamos o **teste da razão para convergência absoluta**. Ele tem o mesmo formato do teste da razão original, mas a razão é entre dois termos consecutivos **em módulo**.

2. Façamos a razão:

   $$
   \lim_{k\to\infty}\frac{|a_{k+1}|}{|a_k|} = \lim_{k\to\infty}\frac{\dfrac{(k+1)^2+4}{2^{k+1}}}{\dfrac{k^2+4}{2^k}} = \lim_{k\to\infty}\frac{(k+1)^2+4}{2\,(k^2+4)}
   $$

3. Expandindo $(k+1)^2+4 = k^2+2k+5$, o limite fica:

   $$
   \lim_{k\to\infty}\frac{k^2+2k+5}{2(k^2+4)} = \frac{1}{2} < 1
   $$

4. Como o limite é menor que $1$, a série dos módulos converge.

:::result
$\displaystyle\sum_{k=1}^{\infty}(-1)^k\frac{k^2+4}{2^k}$ é **absolutamente convergente**.
:::
::::

## 4. Convergência condicional {#condicional kicker="quando o sinal salva a série" toc="Convergência condicional"}

Uma série pode convergir sem que a série dos módulos convirja. Nesse caso, dizemos que a convergência depende dos sinais.

:::formula[Definição (convergência condicional)]
Uma série $\displaystyle\sum_{k=1}^{\infty} a_k$ é dita **condicionalmente convergente** quando a série original converge, porém a série $\displaystyle\sum_{k=1}^{\infty} |a_k|$ é divergente.
:::

::::example{n="7"}
#### Série alternada com $k/\ln k$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} (-1)^k\frac{k}{\ln k}$ é absolutamente convergente, condicionalmente convergente ou divergente.

1. Olhamos para o limite do termo geral. Como $k/\ln k \to \infty$, temos $\lim_{k\to\infty}|a_k| = \infty$, e portanto $\displaystyle\lim_{k\to\infty} a_k \ne 0$.

   $$
   \lim_{k\to\infty} a_k = \lim_{k\to\infty}\left|\frac{k}{\ln k}\right| \neq 0
   $$

2. Pelo teste do $k$-ésimo termo, se $\lim a_k \neq 0$, a série diverge. Logo, a série em questão é **divergente**, e não se encaixa nem em absolutamente convergente nem em condicionalmente convergente.

:::warn[Ponto de partida da série]
Com $k=1$, $\ln 1 = 0$ e o termo não existe. O slide escreve o somatório a partir de $k=1$. Na prática, a série deve começar em $k=2$. Isso não altera a conclusão.
:::

:::result
$\displaystyle\sum_{k=2}^{\infty}(-1)^k\frac{k}{\ln k}$ é **divergente**.
:::
::::

::::example{n="8"}
#### Série harmônica alternada

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} (-1)^k\frac{1}{k}$ é absolutamente convergente, condicionalmente convergente ou divergente.

1. Pelo teste da série alternada, a série é convergente.

2. A série dos termos em módulo é a série harmônica $\displaystyle\sum_{k=1}^{\infty}\frac{1}{k}$, que é divergente.

3. Como a série original converge, mas a série dos módulos diverge, a série harmônica alternada é **condicionalmente convergente**.

:::result
$\displaystyle\sum_{k=1}^{\infty}(-1)^k\frac{1}{k}$ é **condicionalmente convergente**.
:::
::::

::::example{n="9"}
#### Série-$p$ alternada com $0<p\le 1$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} \frac{(-1)^{k-1}}{k^p}$, com $0 < p \le 1$, é absolutamente convergente, condicionalmente convergente ou divergente.

1. Os termos em módulo consecutivos são $|b_k| = \dfrac{1}{k^p}$ e $|b_{k+1}| = \dfrac{1}{(k+1)^p}$. Como $k < k+1$, temos $|b_k| > |b_{k+1}|$.

2. Além disso, $\displaystyle\lim_{k\to\infty} b_k = 0$.

3. Pelo teste das séries alternadas, a série converge.

4. A série dos módulos é $\displaystyle\sum_{k=1}^{\infty}\frac{1}{k^p}$, uma série-$p$ com $p \le 1$, portanto divergente.

5. Logo, a série em questão é **condicionalmente convergente**.

:::result
$\displaystyle\sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k^p}$, com $0<p\le 1$, é **condicionalmente convergente**.
:::
::::

::::example{n="10"}
#### Série alternada com $1/\ln k$

**Enunciado:** decida se a série $\displaystyle\sum_{k=1}^{\infty} \frac{(-1)^{k-1}}{\ln k}$ é absolutamente convergente, condicionalmente convergente ou divergente.

1. Os termos em módulo consecutivos são $|b_k| = \dfrac{1}{\ln k}$ e $|b_{k+1}| = \dfrac{1}{\ln(k+1)}$. Como $\ln k < \ln(k+1)$, temos $|b_k| > |b_{k+1}|$.

2. Além disso, $\displaystyle\lim_{k\to\infty} b_k = 0$.

3. Pelo teste das séries alternadas, a série original converge.

4. Para a série dos módulos, vale $\dfrac{1}{\ln k} > \dfrac{1}{k}$ para $k \ge 2$, porque $\ln k < k$. Como a série harmônica $\displaystyle\sum\frac1k$ diverge, pelo teste da comparação a série dos módulos também diverge.

5. Logo, a série em questão é **condicionalmente convergente**.

:::warn[Ponto de partida da série]
Com $k=1$, $\ln 1 = 0$ e o termo não existe. O slide escreve o somatório a partir de $k=1$, mas a série deve começar em $k=2$.
:::

:::result
$\displaystyle\sum_{k=2}^{\infty}\frac{(-1)^{k-1}}{\ln k}$ é **condicionalmente convergente**.
:::
::::

## 5. Referências {#referencias kicker="bibliografia da aula" toc="Referências"}

- ANTON, Howard. *Cálculo*, volume 1, 10. ed. Porto Alegre: Bookman, 2014.
- LEITHOLD, Louis. *O Cálculo com Geometria Analítica*, 3. ed. São Paulo: Harbra, 1994.
- SWOKOWSKI, Earl William. *Cálculo com Geometria Analítica*, 2. ed. São Paulo: Makron Books, 1994.
- THOMAS, George B. *Cálculo*, volume 1, 11. ed. São Paulo: Pearson, 2009.

:::cheat
#### Teste da comparação no limite

$$
\lim_{k\to\infty}\frac{a_k}{b_k}=c
$$

Para séries de termos positivos. Com $0<c<\infty$, ambas convergem ou ambas divergem.

#### Casos de limite zero ou infinito

- $\lim a_k/b_k = 0$ e $\sum b_k$ converge $\Rightarrow$ $\sum a_k$ converge.
- $\lim a_k/b_k = \infty$ e $\sum b_k$ diverge $\Rightarrow$ $\sum a_k$ diverge.

#### Convergência absoluta

$$
\sum_{k=1}^{\infty}|a_k| \text{ converge} \quad\Rightarrow\quad \sum_{k=1}^{\infty}a_k \text{ é absolutamente convergente}
$$

#### Convergência condicional

$\sum a_k$ converge, mas $\sum |a_k|$ diverge.

#### Teste da razão para convergência absoluta

$$
\lim_{k\to\infty}\frac{|a_{k+1}|}{|a_k|} = L \quad (L<1 \Rightarrow \text{absolutamente convergente})
$$

#### Séries de comparação usadas

- $\sum \dfrac{1}{k^p}$ (série-$p$): converge se $p>1$ e diverge se $p\le 1$.
- $\sum \dfrac{1}{2^k}$ (geométrica com $a=\frac12$ e $r=\frac12$): converge.
- $\sum \dfrac{1}{k}$ (harmônica): diverge.
- Série alternada $\sum (-1)^{k-1} b_k$ com $b_k$ decrescente e $b_k \to 0$: converge.

#### Teste do k-ésimo termo

Se $\lim a_k \neq 0$ (ou não existe), a série diverge.
:::
