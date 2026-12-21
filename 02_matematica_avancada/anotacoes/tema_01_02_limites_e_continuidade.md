# Tema 01 e 02: Limite - Conceitos, Propriedades e Exemplos

**Data:** 21/12/2026 | **Status:** Em andamento

## 1. O Roadmap da Matéria

1. **Tema 1 - Apresentação da Disciplina:** Visão geral de Matemática Avançada e sua base no Cálculo Diferencial e Integral.
2. **Tema 2 - Limite: Conceitos, Propriedades e Exemplos:** Ideia intuitiva de limite, limites laterais, vizinhança, continuidade, cálculo de limites, limites no infinito e assíntotas.
3. **Tema 3 - Derivadas: Conceitos, Propriedades e Cálculos:** Definição de derivada, propriedades e regras de cálculo.
4. **Tema 4 - Derivadas: Aplicações:** Uso de derivadas para analisar funções, taxas de variação e problemas práticos.
5. **Tema 5 - Integrais: Conceitos, Propriedades e Técnicas de Integração:** Conceito de integral, propriedades básicas e técnicas de integração.
6. **Tema 6 - Integrais: Aplicações:** Uso de integrais no cálculo de áreas e problemas práticos.

## 2. O Que É Limite, Limites Laterais e Vizinhança

O limite serve para olhar o comportamento de uma função quando $x$ chega bem perto de um valor $a$. Ele não olha só o valor exato da função naquele ponto, mas sim para onde o resultado está indo enquanto $x$ se aproxima.

### Notação dos Limites

| Notação | Nome | O que significa |
| --- | --- | --- |
| $x \to a^-$ | Limite pela esquerda | Aproximação por valores menores que $a$. |
| $x \to a^+$ | Limite pela direita | Aproximação por valores maiores que $a$. |
| $x \to a$ | Limite bilateral | Comparação entre os dois lados (esquerda e direita). |

O limite bilateral só existe quando o resultado pela esquerda e o resultado pela direita dão iguais. Se os dois lados derem valores diferentes, o limite bilateral não existe.

### Funções Definidas por Partes

Em funções divididas em duas linhas, você precisa olhar a condição (`<=` ou `>`) para saber qual fórmula usar em cada lado:

* **Exemplo 1:** $g(x) = x^2$ para $x \le 4$ e $g(x) = x + 4$ para $x > 4$.
  * Pela esquerda ($x \to 4^-$): usa $x^2$, que dá $4^2 = 4 \times 4 = 16$.
  * Pela direita ($x \to 4^+$): usa $x + 4$, que dá $4 + 4 = 8$.
  * Como $16 \ne 8$, o limite bilateral não existe.

* **Exemplo 2:** $x^2$ para $x \le 3$ e $x + 5$ para $x > 3$.
  * Pela esquerda ($x \to 3^-$): $3 \times 3 = 9$.
  * Pela direita ($x \to 3^+$): $3 + 5 = 8$.
  * Deu diferente, então não é bilateral.

* **Exemplo 3:** $3x + 2$ para $x \le 2$ e $x^2 + 4$ para $x > 2$.
  * Pela esquerda ($x \to 2^-$): $3 \times 2 + 2 = 8$.
  * Pela direita ($x \to 2^+$): $2^2 + 4 = 8$.
  * Como deu $8$ dos dois lados, o limite bilateral existe e vale $8$.

* **Exemplo 4:** $2x + 1$ para $x \le 2$ e $x^2 + 1$ para $x > 2$.
  * Os dois lados dão $5$, então o limite bilateral existe e vale $5$.

* **Exemplo 5:** $2x + 3$ para $x \le 3$ e $x^2 - 1$ para $x > 3$.
  * Pela esquerda dá $9$ e pela direita dá $8$, então o limite bilateral não existe.

* **Lembrete de potenciação:** Cuidado para não confundir potência com multiplicação por $2$. Por exemplo, $4^2 = 4 \times 4 = 16$ (e não $12$) e $3^2 = 3 \times 3 = 9$.

### Vizinhança

Vizinhança é um intervalo aberto ao redor de um número central $z$, com raio $r$, escrito assim:

$$]z - r, z + r[$$

Os dois extremos ficam de fora porque o intervalo é aberto.

* **Centro $z = 10$, raio $r = 3$:** faz $10 - 3 = 7$ e $10 + 3 = 13$. A vizinhança é $]7, 13[$. Nem o $7$ nem o $13$ entram no intervalo.
* **Centro $z = 20$, raio $r = 5$:** a vizinhança é $]15, 25[$. O $15$ não faz parte porque o intervalo fica aberto.

*(Nota: a definição formal com epsilon e delta ficou pendente para a próxima etapa de estudo.)*

## 3. Continuidade e Cálculo de Limites

### Continuidade em um Ponto

Uma função é contínua em um ponto quando três coisas acontecem ao mesmo tempo:

1. A função está definida nesse ponto (existe valor ali).
2. O limite bilateral existe (esquerda e direita dão o mesmo resultado).
3. O valor do limite bate com o valor da função no ponto.

### Substituição Direta, Fatoração e Racionalização

* **Polinômios:** basta substituir o valor de $x$ direto na expressão.
* **Funções racionais (frações):** também dá para substituir direto, desde que o denominador não zere.
* **Quando dá indeterminação ($0/0$):** usamos fatoração, simplificação ou racionalização para destravar a conta antes de substituir.

Exemplos práticos:

* **Racionalização:** em $\frac{\sqrt{x} - 1}{x - 1}$ quando $x \to 1$, substituir direto zera em cima e em baixo. Racionalizando e simplificando, o limite resulta em $1/2$.
* **Ajuste para ficar contínua:** em uma função por partes onde queremos continuidade em $x = 1$, o valor $a$ no ponto precisa ser igual ao limite da parte racional. Nesse caso, o limite dá $3/2$, então $a = 3/2$.

### Propriedades Operatórias

As propriedades permitem separar e calcular limites usando soma, diferença, produto, quociente (quando o denominador não zera), raiz e potência. Esse bloco foi introduzido e ainda precisa de mais prática para fixar bem.

### Domínio vs. Descontinuidade

Nem todo número fora do domínio é um ponto isolado de descontinuidade. Vale separar os três casos:

| Função | O que acontece |
| --- | --- |
| $f(x) = \frac{x}{x^2 + 1}$ | Não tem descontinuidade nos reais, pois o denominador nunca zera. |
| $g(x) = \frac{x}{x^2 - 1}$ | Tem descontinuidades em $x = -1$ e $x = 1$, onde o denominador zera. |
| $h(x) = \frac{1}{\sqrt{x}}$ | Só existe para $x > 0$. Os valores $x \le 0$ ficam fora do domínio da função. |

## 4. Limites Infinitos, Limites no Infinito e Assíntotas

### Limites Infinitos em um Ponto

Quando $x$ se aproxima de um valor que faz o denominador chegar perto de zero, o resultado da divisão começa a crescer sem parar, indo para $+\infty$ ou $-\infty$. Isso acontece, por exemplo, em:

* $x + 2$ para $x \le 2$ e $\frac{1}{x - 2}$ para $x > 2$: pela esquerda dá $4$, e pela direita o denominador se aproxima de zero ($1/0$).
* $x + 3$ para $x \le 1$ e $\frac{1}{x - 1}$ para $x > 1$: pela esquerda dá $4$, e pela direita aparece $1/0$.

### Limites no Infinito

Aqui não chegamos perto de um número fixo, mas analisamos para onde a função vai quando $x$ fica muito grande positivo ($x \to +\infty$) ou muito grande negativo ($x \to -\infty$).

* Exemplo: quando $x \to -\infty$, $e^x \to 0$.

### Assíntota Vertical e Assíntota Horizontal

| Tipo | Reta | Quando existe |
| --- | --- | --- |
| **Assíntota vertical** | $x = a$ | Quando pelo menos um dos limites laterais em $a$ tende a $+\infty$ ou $-\infty$. |
| **Assíntota horizontal** | $y = L$ | Quando o limite da função tende a um número fixo $L$ conforme $x \to +\infty$ ou $x \to -\infty$ (basta acontecer em pelo menos um sentido). |

Na prática, para procurar candidatos a assíntota vertical em frações simples, costumamos olhar o valor que zera a parte de baixo (ex.: em $x - 9 = 0$ testamos $x = 9$; em $x - 7 = 0$ testamos $x = 7$).

Atenção: se os dois limites laterais derem números finitos, mesmo sendo diferentes (como $16$ e $8$ na função $g(x)$ do Exemplo 1), não existe assíntota vertical.

## Pontos de Atenção

> **Pegadinha de Prova:** Os extremos da vizinhança nunca entram no intervalo porque ela é aberta ($]z - r, z + r[$). Além disso, limites laterais finitos e diferentes (como $16$ e $8$) significam que o limite bilateral não existe, mas também não criam assíntota vertical (para existir, pelo menos um lado precisa ir para $+\infty$ ou $-\infty$). Cuidado também com a notação $a^-$ (esquerda) e $a^+$ (direita) e para não confundir região fora do domínio com descontinuidade.
> **Conceito Chave:** Em função definida por partes, olhe sempre a condição (`<=` ou `>`) de cada linha para calcular esquerda e direita; se os dois lados derem o mesmo número, existe limite bilateral, e se bater com o valor da função no ponto, ela é contínua ali. Nas contas de potência, lembre que $4^2 = 4 \times 4 = 16$ (não $12$), e sempre confira se o denominador zera antes de usar substituição direta.
