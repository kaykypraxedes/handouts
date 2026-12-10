```
 _____   ___    ___   _     
|  __ \ / _ \  / _ \ | |    
| |  \// /_\ \/ /_\ \| |    
| | __ |  _  ||  _  || |    
| |_\ \| | | || | | || |____
 \____/\_| |_/\_| |_/\_____/
```

**Autor: Kayky Moreira Praxedes**

---

# Sumário

- [1. Matrizes](#1-matrizes)
- [2. Sistemas Lineares](#2-sistemas-lineares)
- [3. Vetores](#3-vetores)
- [4. Retas e Planos](#4-retas-e-planos)
- [5. Espaços e Subespaços](#5-espaços-e-subespaços)
- [6. Autovalores e Diagonalização](#6-autovalores-e-diagonalização)
- [Apêndice A. Deduções Complementares](#apêndice-a-deduções-complementares)
- [Apêndice B. Seções Cônicas](#apêndice-b-seções-cônicas)

---

# 1. Matrizes

## Linhas, Colunas e Elementos:

Uma **matriz** organiza números em linhas e colunas. Uma matriz de tamanho $m\times n$ tem $m$ linhas e $n$ colunas. Na notação $A=(a_{ij})$, o primeiro índice indica a linha e o segundo indica a coluna.

$$
A=\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6
\end{bmatrix}
$$

A matriz $A$ tem tamanho $2\times3$. O elemento $a_{21}=4$ está na segunda linha e na primeira coluna. Inverter os índices muda a posição consultada: $a_{12}=2$. 

> Duas matrizes são **iguais** quando têm o mesmo tamanho e são iguais em cada posição.

Uma **matriz quadrada de ordem $n$** tem $n$ linhas e $n$ colunas. Sua **diagonal principal** é formada pelos elementos $a_{11},a_{22},\ldots,a_{nn}$.

## Operações com Matrizes:

### Soma, Subtração e Produto por Escalar:

Para somar ou subtrair duas matrizes de mesmo tamanho, somamos ou subtraímos os elementos que ocupam a mesma posição. Para multiplicar uma matriz por um **escalar** real, multiplicamos cada elemento por esse número. Por exemplo, sejam:

$$
A=\begin{bmatrix}
1&2\\
3&4
\end{bmatrix}, \qquad B=\begin{bmatrix}
2&0\\
1&3
\end{bmatrix}
$$

Então:

$$
A+B=\begin{bmatrix}
3&2\\
4&7
\end{bmatrix}, \qquad 2A=\begin{bmatrix}
2&4\\
6&8
\end{bmatrix}
$$

Uma **matriz nula** ($\mathbf{0}_{m\times n}$) tem todos os elementos iguais a zero.

### Produto Matricial:

No produto $AB$, cada elemento resulta de combinar **uma linha de $A$ com uma coluna de $B$**. Multiplicamos os elementos correspondentes e somamos os produtos. 

> O número de colunas de $A$ tem de ser igual ao número de linhas de $B$.

Se $A$ tem tamanho $m\times n$ e $B$ tem tamanho $n\times p$, o produto $C=AB$ tem tamanho $m\times p$. O elemento da linha $i$ e coluna $j$ é:

$$
c_{ij}=\sum_{k=1}^{n}a_{ik}b_{kj}
$$

Com as matrizes do exemplo anterior, obtemos:

$$
AB=\begin{bmatrix}
1&2\\
3&4
\end{bmatrix} \cdot \begin{bmatrix}
2&0\\
1&3
\end{bmatrix} = 
\begin{bmatrix}
4&6\\
10&12
\end{bmatrix}
$$

> A ordem dos fatores importa. Por exemplo, a primeira entrada de $BA$ é $2\cdot1+0\cdot3=2$, enquanto a primeira entrada de $AB$ é $4$.

A **matriz identidade** $I_n$ tem ordem $n$, diagonal principal formada por uns e os demais elementos iguais a zero. Para uma matriz $A$ de tamanho $m\times n$, vale $I_mA=A=AI_n$.

## Matriz Transposta:

A **transposta** $A^t$ transforma cada linha de $A$ em uma coluna, mantendo a ordem dos elementos. Se $A$ tem tamanho $m\times n$, sua transposta tem tamanho $n\times m$.

$$
A=\begin{bmatrix}
1&2&3\\
4&5&6
\end{bmatrix},
\qquad
A^t=\begin{bmatrix}1&4\\
2&5\\
3&6
\end{bmatrix}
$$

| Operação | Propriedade |
| --- | --- |
| Transpor duas vezes | $(A^t)^t=A$ |
| Transpor uma soma | $(A+B)^t=A^t+B^t$ |
| Transpor um produto por escalar | $(\alpha A)^t=\alpha A^t$ |
| Transpor um produto de matrizes | $(AB)^t=B^tA^t$ |

> As deduções dessas propriedades estão no Apêndice A.

---

# 2. Sistemas Lineares

## Representação Matricial:

Uma **solução de um sistema linear** é uma escolha de valores para as incógnitas que satisfaz todas as equações ao mesmo tempo. Considere o sistema:

$$
\begin{cases}
2x+y-2z=10\\
3x+2y+2z=1\\
5x+3z=4
\end{cases}
$$

Esse sistema pode ser escrito como um produto matricial $AX=B$:

$$
\begin{cases}
2x+y-2z=10\\
3x+2y+2z=1\\
5x+3z=4
\end{cases} \quad \Rightarrow \quad \begin{bmatrix}
2x&1y&-z\\
2x&2y&2z\\
5x&0y&3z
\end{bmatrix} = \begin{bmatrix}
10\\
1\\
4
\end{bmatrix}\\
\Rightarrow \quad \begin{bmatrix}
2&1&-2\\
2&2&2\\
5&0&3
\end{bmatrix} \cdot \begin{bmatrix}
x\\
y\\
z
\end{bmatrix} = \begin{bmatrix}
10\\
1\\
4
\end{bmatrix} \quad \Rightarrow \quad AX=B 
$$

## Escalonamento:

**Escalonar** é usar operações entre as linhas aos dois lados da equação para eliminar incógnitas. Pode-se:

- Trocar duas linhas de lugar.
- Multiplicar uma linha por um escalar não nulo
- Somar a uma linha um múltiplo de outra.

> Na prática, o que está sendo feito são operações básicas de matrizes (como somas e subtrações) e trocas de linhas.

Por exemplo, no sistema:

$$
\begin{cases}
x+y=3\\
2x+3y=7
\end{cases} \quad \Rightarrow \quad \begin{bmatrix} 
1&1\\
2&3
\end{bmatrix} \begin{bmatrix} 
x\\
y
\end{bmatrix} = \begin{bmatrix} 
3\\
7
\end{bmatrix}
$$

Se for feito $L_2\leftarrow L_2-2L_1$ de cada lado:

$$
\begin{bmatrix} 
1&1\\
2&3
\end{bmatrix} \begin{bmatrix} 
x\\
y
\end{bmatrix} - \begin{bmatrix} 
0&0\\
2&2
\end{bmatrix} \begin{bmatrix} 
x\\
y
\end{bmatrix} = \begin{bmatrix} 
3\\
7
\end{bmatrix} - \begin{bmatrix} 
0\\
6
\end{bmatrix}\\
\Rightarrow \quad \left( \begin{bmatrix} 
1&1\\
2&3
\end{bmatrix} - \begin{bmatrix} 
0&0\\
2&2
\end{bmatrix} \right) \begin{bmatrix} 
x\\
y
\end{bmatrix} = \begin{bmatrix} 
3\\
7
\end{bmatrix} - \begin{bmatrix} 
0\\
6
\end{bmatrix} \\ \Rightarrow \quad \begin{bmatrix} 
1&1\\
0&1
\end{bmatrix} \begin{bmatrix} 
x\\
y
\end{bmatrix} = \begin{bmatrix} 
3\\
1
\end{bmatrix}
$$

Nisso, tem-se que $x+y=3$ e $y=1$. Substituindo $y$ na primeira, $x=2$.

### Tipos de Escalonamento:

- **Matriz escalonada:** Na convenção (escada invertida), o primeiro elemento não nulo de cada linha é seu **pivô**. Abaixo de cada pivô há apenas zeros, e as linhas nulas ficam no fim.
- **Matriz escalonada reduzida:** Na forma conveção, cada pivô vale $1$ e é o único elemento não nulo de sua coluna. O **método de Gauss-Jordan** leva a matriz até essa forma.

### Matriz Aumentada:

A **matriz aumentada** $[A\mid B]$ é uma forma compacta de registrar as mesmas contas (as operações matriciais são omitidas). No exemplo anterior:

$$
\left[\begin{array}{cc|c}
1&1&3\\
2&3&7
\end{array}\right]
\xrightarrow{L_2\leftarrow L_2-2L_1}
\left[\begin{array}{cc|c}
1&1&3\\
0&1&1
\end{array}\right]
$$

> Trata-se apenas de um recurso visual.

### Variáveis Livres:

Uma **variável livre** corresponde a uma coluna de incógnita sem pivô. Se o sistema é compatível, podemos atribuir qualquer valor real a essa variável e calcular as demais.

Por exemplo, se após o escalonamento restam $x-z=1$ e $y+2z=2$, a variável $z$ é livre. Tomando $z=t$, obtemos **infinitas soluções**:

$$
(x,y,z)=(1+t,\ 2-2t,\ t)
\qquad t\in\mathbb R
$$

### Sistemas Incompatíveis:

Um **sistema incompatível** não tem solução. No escalonamento, isso aparece como uma linha com todos os coeficientes nulos e termo independente diferente de zero:

$$
\left[\begin{array}{ccc|c}0&0&0&3\end{array}\right]
\quad\Longleftrightarrow\quad 0=3
$$

Uma linha inteiramente nula, inclusive à direita da barra, representa $0=0$: a equação é redundante e pode ser descartada.

### Sistemas Homogêneos:

Um **sistema homogêneo** tem a forma $AX=\mathbf{0}$. Como todos os termos independentes são zero, $X=\mathbf{0}$ sempre satisfaz o sistema. Essa é a **solução trivial**. 

> Se houver uma variável livre, haverá também soluções não triviais. Por exemplo, o sistema formado pela equação $x-y=0$ tem soluções $(t,t)$ para todo $t\in\mathbb R$.

## Matriz Inversa:

Uma matriz quadrada $A$ de ordem $n$ é **inversível** quando existe uma matriz $A^{-1}$ tal que $AA^{-1}=A^{-1}A=I_n$. Uma matriz quadrada sem inversa é **singular**.

Para encontrar a inversa, pode-se uitilizar o escalonamento. Por exemplo, para: 

$$
A=\begin{bmatrix} 
1&2 \\ 3&4 \end{bmatrix}
$$

Tem-se que:

$$
AA^{-1}=I_n \quad \Rightarrow \quad \begin{bmatrix}
1&2\\
3&4
\end{bmatrix}A^{-1}=\begin{bmatrix}
1&0\\
0&1
\end{bmatrix}
$$
Pode-se montar a matriz aumentada $[A\mid I_n]$ e realizar o escalonamento até que se obtenha $[I_n\mid A^{-1}]$, que na prática representa $I_n\,A^{-1}=A^{-1}$ .

$$
\begin{aligned}
\left[\begin{array}{cc|cc}
1&2&1&0\\
3&4&0&1
\end{array}\right] \quad
&\Rightarrow \quad \left[\begin{array}{cc|cc}
1&0&-2&1\\
0&1&3/2&-1/2
\end{array}\right] \\
&\Rightarrow \quad 
A^{-1}=\begin{bmatrix}-2&1 \\ 3/2&-1/2\end{bmatrix}
\end{aligned}
$$

Se o bloco esquerdo tiver menos de $n$ pivôs, $A$ é singular.

> Se $A$ é inversível, multiplicar os dois lados de $AX=B$ por $A^{-1}$ dá $X=A^{-1}B$. Assim, para cada coluna $B$, o sistema tem exatamente uma solução.

| Operação | Propriedade para matrizes inversíveis |
| --- | --- |
| Inverter duas vezes | $(A^{-1})^{-1}=A$ |
| Inverter um produto | $(AB)^{-1}=B^{-1}A^{-1}$ |
| Inverter a transposta | $(A^t)^{-1}=(A^{-1})^t$ |

> As deduções dessas propriedades estão no Apêndice A.

## Determinantes:

O **determinante** associa um número a uma matriz quadrada. Seu valor permite testar a invertibilidade: $A$ é inversível exatamente quando $\det(A)\ne0$. 

Para uma matriz de ordem $1$, o determinante é seu único elemento. Para ordem $2$, usamos

$$
\det\begin{bmatrix}a&b\\
c&d
\end{bmatrix}=ad-bc
$$

Para a matriz da seção anterior, $\det(A)=1\cdot4-2\cdot3=-2$ (inversível).

### Expansão por Cofatores:

A **expansão por cofatores** reduz um determinante a determinantes de ordem menor. Cada termo vem de um elemento e da submatriz que sobra ao retirar sua linha e sua coluna. 

> Existem outros métodos. Para matrizes grandes, a expansão pode exigir muitas contas, e técnicas mais eficientes são estudadas em Métodos Numéricos.

Escolhemos uma linha $i$. Para cada elemento $a_{ij}$ dessa linha, formamos a submatriz $M_{ij}$ retirando a linha $i$ e a coluna $j$. O **cofator** inclui o sinal da posição:

$$
C_{ij}=(-1)^{i+j}\det(M_{ij})
$$

O determinante é a soma dos produtos dos elementos da linha por seus cofatores, $\det(A)=\sum_{j=1}^{n}a_{ij}C_{ij}$. 

> Também pode-se expandir por qualquer coluna. Escolher uma linha ou coluna com vários zeros reduz a conta, pois cada entrada nula elimina um termo.

Por exemplo, na matriz abaixo, a primeira linha tem apenas um elemento diferente de zero:

$$
A=\begin{bmatrix}
0&2&0\\
1&3&4\\
2&1&1
\end{bmatrix}
$$

O elemento $a_{12}=2$ está na primeira linha e na segunda coluna. Ao retirar essa linha e essa coluna, sobram as entradas $1,4$ e $2,1$. Como $1+2$ é ímpar, o sinal do cofator é negativo:

$$
\begin{aligned}
\det(M_{12}) &= 1\cdot1-4\cdot2=-7,\\
C_{12} &= -(-7)=7,\\
\det(A) &= 2\cdot7=14
\end{aligned}
$$

> Transpor a matriz preserva o determinante: $\det(A^t)=\det(A)$. Assim, expandir por uma coluna de $A$ equivale a expandir pela linha correspondente de $A^t$.

---

# 3. Vetores

## Deslocamento e Coordenadas:

O **vetor** $\overrightarrow{AB}$ descreve o deslocamento do ponto $A$ ao ponto $B$. O comprimento da seta indica o **módulo**, a reta que a contém indica a **direção** e a ponta da seta indica o **sentido**. 

> Duas setas representam o mesmo vetor quando têm o mesmo módulo, a mesma direção e o mesmo sentido, **mesmo que partam de pontos diferentes**.

![Deslocamento de A até B, com indicação de módulo, direção e sentido](images/screenshot001.png)<br>
*Fonte: Elaborado pelo autor (2025).*

Para obter as coordenadas de $\overrightarrow{AB}$, subtraímos as coordenadas do ponto inicial das do ponto final. Por exemplo, se $A=(1,2)$ e $B=(4,6)$, o deslocamento é:

$$
\overrightarrow{AB}=(4-1,6-2)=(3,4)
$$

Inverter o percurso troca o sinal de cada componente. Quando o ponto final coincide com o inicial, o deslocamento é o **vetor nulo** ($\vec 0$).

### Operações com Vetores:

A soma de dois deslocamentos dá o deslocamento total. Em coordenadas, somamos ou subtraímos as componentes de mesma posição. Multiplicar por um escalar $\alpha$ multiplica cada componente por $\alpha$. Por exemplo, para $\vec v=(3,4)$ e $\vec w=(1,0)$:

$$
\begin{aligned}
\vec v+\vec w &= (4,4)\\
\vec v-\vec w &= (2,4)\\
-2\vec v &= (-6,-8)
\end{aligned}
$$

> As mesmas operações valem em $\mathbb R^n$, componente a componente.

### Ponto Médio de um Segmento:

O **ponto médio** $M$ fica a meio caminho de $A$ até $B$. Para encontrá-lo, pode-se a tirar a média de cada par de coordenadas:

$$
M=\left(\frac{x_A+x_B}{2},\frac{y_A+y_B}{2},\frac{z_A+z_B}{2},\dots,\frac{w_A+w_B}{2}\right)
$$

No exemplo do plano, usamos apenas as duas primeiras coordenadas:

$$
M=\left(\frac{1+4}{2},\frac{2+6}{2}\right)=\left(\frac{5}{2},4\right)
$$

Percorrer metade do deslocamento a partir do ponto inicial tem o mesmo resultado:

$$
M=(1,2)+\dfrac12(3,4)=\left(\dfrac52,4\right)
$$

## Módulo e Vetor Unitário:

O **módulo** ou **norma** $\|\vec v\|$ é o comprimento do vetor. No plano, as componentes horizontal e vertical formam os catetos de um triângulo retângulo. Pelo teorema de Pitágoras, o comprimento da hipotenusa é

$$
\|\vec v\|=\sqrt{v_1^2+v_2^2}
$$

![Componentes horizontal e vertical de um vetor no plano](images/screenshot002.png)<br>
*Fonte: Elaborado pelo autor (2025).*

No espaço, aplicamos Pitágoras uma segunda vez. Os catetos agora são o comprimento da projeção no plano $xy$ e o valor absoluto da terceira componente.

![Relação entre o módulo de um vetor no espaço e sua projeção no plano](images/screenshot003.png)<br>
*Fonte: **Adaptado** de SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 168.*

A distância entre dois pontos em um espaço $\mathbb R^n$ é o módulo do deslocamento entre eles:

$$
\|\vec v\|=\sqrt{v_1^2+\cdots+v_n^2}
\qquad
d(A,B)=\|\overrightarrow{AB}\|
$$

Um **vetor unitário** tem módulo igual a $1$. Para obter um vetor unitário com a direção e o sentido de um vetor não nulo, dividimos cada componente pelo módulo. No exemplo de $\vec v=(3,4)$:

$$
\|\vec v\|=5
\qquad
\frac{\vec v}{\|\vec v\|}=\left(\frac35,\frac45\right)
$$

Os **vetores canônicos** $\hat i=(1,0,0)$, $\hat j=(0,1,0)$ e $\hat k=(0,0,1)$ são unitários e apontam nos sentidos positivos dos eixos. As coordenadas de um vetor indicam quanto de cada um entra na sua composição:

$$
(v_1,v_2,v_3)=v_1\hat i+v_2\hat j+v_3\hat k
$$

## Produto Escalar:

O **produto escalar** de dois vetores é o número obtido ao multiplicar as componentes correspondentes e somar os resultados:

$$
\vec v\cdot\vec w=v_1w_1+\cdots+v_nw_n
$$

Para vetores não nulos, esse número também depende do ângulo $\theta$ entre eles:

$$
\vec v\cdot\vec w=\|\vec v\|\,\|\vec w\|\cos\theta
$$

O sinal permite distinguir três casos. O produto é positivo para um ângulo menor que $90^\circ$, zero para um ângulo reto e negativo para um ângulo maior que $90^\circ$.

![Componente do vetor na direção de outro vetor e ângulo entre eles](images/screenshot004.png)<br>
*Fonte: Elaborado pelo autor (2025).*

> Dois vetores são **ortogonais** quando seu produto escalar é zero.

### Projeção Ortogonal:

A **projeção ortogonal** de $\vec v$ sobre um vetor não nulo $\vec w$ é a parte de $\vec v$ na direção de $\vec w$. É a “sombra” de $\vec v$ sobre a reta de direção $\vec w$ quando a projetamos perpendicularmente a essa reta:

$$
\text{proj}_{\vec w}\vec v
=\frac{\vec v\cdot\vec w}{\|\vec w\|^2}\,\vec w
$$

![Decomposição de um vetor em componentes paralela e perpendicular à direção escolhida](images/screenshot005.png)<br>
*Fonte: Elaborado pelo autor (2025).*

Por exemplo, para $\vec v=(3,4)$ e $\vec w=(1,0)$, a projeção é $(3,0)$. Subtraindo-a de $\vec v$, sobra $(0,4)$, a componente perpendicular. A soma das duas recupera o vetor original.

## Produto Vetorial:

Em $\mathbb R^3$, o **produto vetorial** $\vec v\times\vec w$ de dois vetores não paralelos é um vetor perpendicular a ambos. Seu sentido segue a **regra da mão direita**: ao curvar os dedos de $\vec v$ para $\vec w$ pelo menor ângulo, o polegar aponta no sentido do produto. 

> Inverter a ordem dos fatores inverte esse sentido.

![Paralelogramo gerado por dois vetores e produto vetorial apontando para fora da página](images/screenshot006.png)<br>
*Fonte: Elaborado pelo autor (2025).*

O módulo do produto é a **área do paralelogramo** formado pelos vetores. Para vetores não nulos que formam um ângulo $\theta$:

$$
\|\vec v\times\vec w\|=\|\vec v\|\,\|\vec w\|\sin\theta
$$

Vetores paralelos geram área zero e têm produto vetorial nulo. Para calcular o produto por coordenadas, podemos organizar os termos como uma expansão pela primeira linha:

$$
\vec v\times\vec w=
\det\begin{bmatrix}
\hat i&\hat j&\hat k\\
v_1&v_2&v_3\\
w_1&w_2&w_3
\end{bmatrix}
$$

> A dedução para essa relação está no Apêndice A.

Por exemplo, para $\vec v=(1,1,0)$ e $\vec w=(0,1,1)$:

$$
\begin{aligned}
\vec v\times\vec w &= (1-0)\hat i-(1-0)\hat j+(1-0)\hat k\\
&= (1,-1,1)
\end{aligned}
$$

Podemos conferir o resultado pelo produto escalar: $(1,-1,1)$ é ortogonal a cada um dos vetores de partida.

## Produto Misto:

O **produto misto** combina o produto vetorial de dois vetores com o produto escalar de um terceiro. Também pode ser calculado pelo determinante que contém os três vetores nas linhas, na mesma ordem:

$$
(\vec v\times\vec w)\cdot\vec u=
\det \begin{bmatrix}
v_1&v_2&v_3\\
w_1&w_2&w_3\\
u_1&u_2&u_3
\end{bmatrix}
$$

> A dedução para essa relação está no Apêndice A.

Seu **valor absoluto** é o volume do paralelepípedo gerado pelos três vetores. O módulo de $\vec v\times\vec w$ fornece a área da base, e a componente de $\vec u$ perpendicular à base determina a altura.

![Paralelepípedo cuja base é gerada por dois vetores e cuja altura depende do terceiro](images/screenshot007.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 195.*

No exemplo anterior, se o terceiro vetor for $\vec u=(0,0,-2)$, obtemos

$$
(1,-1,1)\cdot(0,0,-2)=-2
$$

> Um produto misto igual a zero indica que os três vetores são **coplanares**, isto é, podem ser representados em um mesmo plano a partir de uma origem comum.

---

# 4. Retas e Planos

## Equações da Reta:

Uma reta fica determinada por um ponto $P_0$ e um **vetor diretor** $\vec v\ne\vec 0$. Partindo de $P_0$, alcançamos qualquer ponto da reta somando um múltiplo de $\vec v$. Essa é a **equação vetorial da reta**:

$$
P=P_0+t\vec v
\qquad t\in\mathbb R
$$

![Ponto da reta e vetor diretor que determina os deslocamentos ao longo dela](images/screenshot008.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 230.*

Por exemplo, tome $P_0=(1,0,1)$ e $\vec v=(1,1,0)$. Escrever a equação vetorial por coordenadas dá as **equações paramétricas**:

$$
r:\quad
\begin{cases}
x=1+t\\
y=t\\
z=1
\end{cases}
\qquad t\in\mathbb R
$$

Quando $t=2$, chegamos ao ponto $(3,2,1)$. A coordenada $z$ permanece constante porque a terceira componente do vetor diretor é zero.

A **forma simétrica** resulta de isolar o mesmo parâmetro nas equações. Para $P_0=(x_0,y_0,z_0)$ e $\vec v=(a,b,c)$, quando as três componentes são diferentes de zero:

$$
\frac{x-x_0}{a}=\frac{y-y_0}{b}=\frac{z-z_0}{c}
$$

> Se uma componente do vetor diretor for zero, conservamos a equação da coordenada constante. No exemplo, as condições $x-1=y$ e $z=1$ descrevem juntas a reta.

## Equações do Plano:

### Ponto e Vetor Normal:

Um plano fica determinado por um ponto $P_0$ e um **vetor normal** $\vec n\ne\vec 0$, perpendicular ao plano. Um ponto $P$ pertence ao plano quando o deslocamento $\overrightarrow{P_0P}$ é ortogonal a $\vec n$:

$$
\vec n\cdot\overrightarrow{P_0P}=0
$$

![Vetor normal ao plano e deslocamento entre dois pontos do plano](images/screenshot009.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 215.*

Para $\vec n=(a,b,c)$, desenvolver o produto escalar dá a **equação geral do plano**:

$$
ax+by+cz+d=0
$$

Os coeficientes de $x$, $y$ e $z$ são as componentes de uma normal. Para encontrar $d$, substituímos as coordenadas de um ponto conhecido.

Por exemplo, o plano de normal $(1,-1,1)$ que passa por $P_0=(1,0,1)$ tem equação

$$
\pi:\quad x-y+z=2
$$

### Ponto e Duas Direções:

Também podemos descrever um plano por um ponto $P_0$ e dois vetores diretores não nulos e não paralelos, $\vec v$ e $\vec w$. Cada vetor permite variar a posição em uma direção independente. Por isso, a **equação vetorial do plano** usa dois parâmetros:

$$
P=P_0+s\vec v+t\vec w
\qquad s,t\in\mathbb R
$$

Retomando $\vec v=(1,1,0)$ e $\vec w=(0,1,1)$, o produto vetorial é $(1,-1,1)$, precisamente a normal do plano anterior. Com o mesmo ponto $P_0=(1,0,1)$, suas **equações paramétricas** são

$$
\begin{cases}
x=1+s\\
y=s+t\\
z=1+t
\end{cases}
$$

Substituindo essas expressões em $x-y+z$, obtemos $2$ para quaisquer $s$ e $t$. Fixando $t=0$, recuperamos a reta $r$ do exemplo anterior, que está contida no plano.

## Posições Relativas e Interseções:

### Dois Planos:

Se as normais de dois planos são paralelas, os planos podem ser **coincidentes** ou **paralelos distintos**. Basta testar um ponto do primeiro na equação do segundo. Se o ponto satisfizer a equação, os planos coincidem. Caso contrário, não há ponto comum.

Se as normais não são paralelas, os planos se intersectam em uma **reta**. O produto vetorial das normais fornece um vetor diretor dessa reta. Para obter um de seus pontos, resolvemos as duas equações simultaneamente.

Por exemplo, substituir $z=1$ em $x-y+z=2$ deixa $x-y=1$ como única condição sobre $x$ e $y$. Tomando $y=t$, obtemos a reta inteira:

$$
P=(1,0,1)+t(1,1,0)
$$

### Reta e Plano:

Para uma reta de vetor diretor $\vec v$ e um plano de normal $\vec n$, o produto escalar indica se a reta atravessa o plano:

- Se $\vec v\cdot\vec n=0$, testamos um ponto da reta na equação do plano. Se pertencer ao plano, a **reta está contida** nele. Caso contrário, a reta é **paralela e disjunta** do plano.
- Se $\vec v\cdot\vec n\ne0$, a reta é **secante** ao plano. Substituímos suas equações paramétricas na equação do plano e resolvemos para o parâmetro.

Por exemplo, os pontos da reta $P=(1,0,0)+t(0,0,1)$ têm coordenadas $(1,0,t)$. Substituindo essas coordenadas em $x-y+z=2$, encontramos o parâmetro e o ponto de interseção:

$$
1+t=2 \quad\Rightarrow\quad t=1 \quad\Rightarrow\quad P=(1,0,1)
$$

### Duas Retas:

Escolhemos um ponto $P_i$ e um vetor diretor $\vec v_i$ de cada reta. O produto $\vec n=\vec v_1\times\vec v_2$ distingue as direções paralelas das não paralelas.

| Condição | Teste | Posição relativa |
| --- | --- | --- |
| $\vec n=\vec 0$ | $P_2$ pertence à primeira reta | Coincidentes |
| $\vec n=\vec 0$ | $P_2$ está fora da primeira reta | Paralelas distintas |
| $\vec n\ne\vec 0$ | $\overrightarrow{P_1P_2}\cdot\vec n=0$ | Concorrentes |
| $\vec n\ne\vec 0$ | $\overrightarrow{P_1P_2}\cdot\vec n\ne0$ | Reversas |

> **Retas reversas** têm direções não paralelas e não estão em um mesmo plano. Para encontrar o ponto comum de duas **retas concorrentes**, igualamos as coordenadas usando um parâmetro para cada reta. O mesmo ponto pode ser alcançado com valores diferentes dos dois parâmetros.

## Ângulos entre Retas ou entre Planos:

Para duas retas, calculamos o menor ângulo entre as direções usando os vetores diretores. Para dois planos, usamos os vetores normais. Nos dois casos, o valor absoluto garante um ângulo entre $0^\circ$ e $90^\circ$, independentemente do sentido escolhido para cada vetor:

$$
\cos\theta=
\frac{|\vec u\cdot\vec v|}
{\|\vec u\|\,\|\vec v\|}
$$

![Relação entre o ângulo de dois planos e o ângulo de seus vetores normais](images/screenshot010.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 255.*

Por exemplo, os planos $x-y+z=2$ e $z=1$ têm normais $(1,-1,1)$ e $(0,0,1)$. O produto escalar vale $1$ e os módulos são $\sqrt3$ e $1$. O ângulo pode ser obtido de

$$
\cos\theta=\frac{1}{\sqrt3}
$$

## Distâncias:

### De um Ponto a um Plano:

A menor distância de um ponto $Q$ a um plano é medida na direção normal. Escolhendo um ponto $P_0$ no plano, basta tomar o comprimento da projeção de $\overrightarrow{P_0Q}$ nessa direção:

$$
d(Q,\pi)=\frac{|\overrightarrow{P_0Q}\cdot\vec n|}{\|\vec n\|}
$$

![Distância de um ponto ao plano medida na direção normal](images/screenshot011.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 258.*

Se já conhecemos a equação $ax+by+cz+d=0$ e as coordenadas $Q=(x_Q,y_Q,z_Q)$, podemos calcular a distância diretamente:

$$
d(Q,\pi)=\frac{|ax_Q+by_Q+cz_Q+d|}{\sqrt{a^2+b^2+c^2}}
$$

Por exemplo, para $Q=(2,-1,2)$ e $\pi$ dado por $x-y+z=2$, a distância é

$$
d(Q,\pi)=\frac{|2-(-1)+2-2|}{\sqrt3}=\sqrt3
$$

Para obter a **distância entre planos paralelos**, escolhemos qualquer ponto de um deles e calculamos sua distância ao outro.

### De um Ponto a uma Reta:

Escolhemos um ponto $P_0$ da reta e um vetor diretor $\vec v$. Os vetores $\vec v$ e $\overrightarrow{P_0Q}$ formam um paralelogramo cuja altura é a distância procurada. Dividir a área pela base fornece essa altura:

$$
d(Q,r)=\frac{\|\vec v\times\overrightarrow{P_0Q}\|}{\|\vec v\|}
$$

![Segmento perpendicular que liga um ponto à sua projeção sobre a reta](images/screenshot012.png)<br>
*Fonte: Elaborado pelo autor (2025).*

### Entre Duas Retas:

Para **retas paralelas**, escolhemos um ponto de uma e calculamos sua distância à outra pela fórmula de ponto a reta. Para **retas concorrentes** ou **coincidentes**, a distância é zero porque há pontos em comum.

Para **retas reversas**, o vetor $\vec n=\vec v_1\times\vec v_2$ é perpendicular às duas direções. A distância é o comprimento da projeção do deslocamento entre um ponto de cada reta nessa direção comum:

$$
d(r_1,r_2)=\frac{|\overrightarrow{P_1P_2}\cdot\vec n|}{\|\vec n\|}
$$

Por exemplo, considere a reta $r_1$ que passa por $(1,0,1)$ com direção $(1,1,0)$ e a reta $r_2$ que passa por $(1,0,3)$ com direção $(0,1,0)$. O produto vetorial dos diretores é $(0,0,1)$. O deslocamento entre os pontos escolhidos é $(0,0,2)$, já na direção perpendicular a ambas. A distância entre as retas é de duas unidades.

> A distância também permite descrever curvas. Os pontos de uma parábola, por exemplo, estão à mesma distância de um ponto fixo e de uma reta fixa. Essa construção é desenvolvida no Apêndice B, *Seções Cônicas*.

---

# 5. Espaços e Subespaços

## Combinação Linear e Conjunto Gerador:

No capítulo anterior, partimos de $P_0=(1,0,1)$ e usamos os vetores $\vec v=(1,1,0)$ e $\vec w=(0,1,1)$ para percorrer o plano $x-y+z=2$. Consideremos agora apenas os **deslocamentos** a partir de $P_0$. Cada um deles tem a forma

$$
s\vec v+t\vec w=(s,s+t,t)
\qquad s,t\in\mathbb R
$$

Uma **combinação linear** é uma soma de vetores multiplicados por escalares. Por exemplo, $(2,5,3)$ é combinação linear de $\vec v$ e $\vec w$, pois $2\vec v+3\vec w=(2,5,3)$. Já o vetor $(2,0,3)$ fica fora desse conjunto: a primeira e a terceira coordenadas exigiriam $s=2$ e $t=3$, o que daria $5$ na segunda coordenada.

O **espaço gerado** por uma família de vetores é o conjunto de todas as suas combinações lineares. No exemplo, a segunda coordenada é sempre a soma da primeira com a terceira. Reciprocamente, qualquer vetor com essa propriedade pode ser escrito como $(s,s+t,t)$. Portanto, $\{\vec v,\vec w\}$ é um **conjunto gerador** do plano

$$
W=\{(x,y,z)\in\mathbb R^3:x-y+z=0\}
$$

O plano $W$ passa pela origem. Ao somar $P_0$ a cada deslocamento de $W$, recuperamos os pontos do plano $x-y+z=2$ do capítulo anterior.

## Independência Linear:

Uma família de vetores é **linearmente independente** (LI) quando a única maneira de obter o vetor nulo por combinação linear é escolher todos os coeficientes iguais a zero. Se existir uma combinação que produza o vetor nulo com algum coeficiente diferente de zero, a família é **linearmente dependente** (LD).

Para testar os dois geradores do plano $W$, igualamos sua combinação ao vetor nulo:

$$
s\vec v+t\vec w=\vec 0
\quad\Longleftrightarrow\quad
(s,s+t,t)=(0,0,0)
$$

A primeira coordenada exige $s=0$ e a terceira exige $t=0$. Logo, os dois vetores são LI. Se acrescentarmos $\vec u=\vec v+\vec w$, a nova família continuará gerando o mesmo plano, mas será LD. Basta observar a relação $\vec v+\vec w-\vec u=\vec 0$.

Para testar uma família em $\mathbb R^n$, colocamos os vetores nas colunas de uma matriz $M$ e resolvemos o sistema homogêneo $MX=\mathbf 0$. Um pivô em cada coluna indica independência. Uma variável livre permite construir uma solução não trivial e indica dependência.

Quando $M$ é quadrada, o teste também pode ser feito pelo determinante: as colunas são LI exatamente quando $\det(M)\ne0$. Para três vetores de $\mathbb R^3$, isso tem uma interpretação geométrica. O valor absoluto do produto misto é o volume do paralelepípedo que eles geram. Um volume diferente de zero indica que os três vetores são LI.

## Subespaços:

Um **subespaço** de $\mathbb R^n$ é um subconjunto $W$ que contém o vetor nulo e é fechado em relação à soma e à multiplicação por escalar. Isso exige que

- $\vec u+\vec v\in W$ para quaisquer $\vec u,\vec v\in W$
- $\alpha\vec v\in W$ para qualquer $\vec v\in W$ e qualquer $\alpha\in\mathbb R$

O plano $x-y+z=0$ satisfaz as condições. A origem pertence a ele, somar duas soluções preserva a igualdade e multiplicar uma solução por um escalar também a preserva. O mesmo argumento vale para o conjunto de soluções de qualquer sistema homogêneo $AX=\mathbf 0$.

O plano $x-y+z=2$ já falha no teste da origem. Outro exemplo é o primeiro quadrante do plano, incluindo os eixos. Ele contém a origem e o vetor $(1,0)$, mas multiplicar esse vetor por $-1$ dá $(-1,0)$, que fica fora do quadrante.

## Base e Dimensão:

Uma **base** de um subespaço $W$ é um conjunto de vetores que gera $W$ e é linearmente independente. Gerar o subespaço garante que todo vetor de $W$ admite uma representação. A independência garante que, fixada a ordem dos vetores da base, os coeficientes dessa representação são únicos.

Os vetores $\vec v=(1,1,0)$ e $\vec w=(0,1,1)$ formam uma base do plano $x-y+z=0$. Na base ordenada $(\vec v,\vec w)$, as coordenadas do vetor $(2,5,3)$ são $(2,3)$: esses são os coeficientes que multiplicam os dois vetores da base.

A **dimensão** de $W$ é o número de vetores de qualquer uma de suas bases. O plano do exemplo tem dimensão $2$, embora seus vetores sejam escritos com três coordenadas na base canônica de $\mathbb R^3$.

| Dimensão | Subespaços de $\mathbb R^2$ | Subespaços de $\mathbb R^3$ |
| --- | --- | --- |
| $0$ | Apenas a origem | Apenas a origem |
| $1$ | Retas pela origem | Retas pela origem |
| $2$ | Todo o plano $\mathbb R^2$ | Planos pela origem |
| $3$ | — | Todo o espaço $\mathbb R^3$ |

### Bases Ortogonais e Ortonormais:

Uma **base ortogonal** tem vetores dois a dois ortogonais. Se cada vetor da base também tem módulo igual a $1$, a base é **ortonormal**.

O **processo de Gram-Schmidt** transforma uma base em uma base ortogonal do mesmo subespaço. Conservamos o primeiro vetor. De cada vetor seguinte, subtraímos suas projeções sobre os vetores ortogonais já obtidos.

![Ortogonalização de uma base por subtração de projeções](images/screenshot013.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 352.*

No plano $W$, conservamos $\vec v=(1,1,0)$. Para retirar de $\vec w=(0,1,1)$ a componente paralela a $\vec v$, calculamos

$$
\text{proj}_{\vec v}\vec w
=\frac{\vec w\cdot\vec v}{\vec v\cdot\vec v}\,\vec v
=\tfrac12(1,1,0)
$$

A diferença é $(-1/2,1/2,1)$. Podemos multiplicá-la por $2$ para trabalhar com $\vec q=(-1,1,2)$. O produto $\vec v\cdot\vec q=-1+1+0=0$ confirma a ortogonalidade. Como $\vec q=2\vec w-\vec v$, podemos recuperar $\vec w$ a partir de $\vec v$ e $\vec q$. Assim, a nova base continua gerando $W$.

Para obter uma base ortonormal, dividimos cada vetor pelo próprio módulo:

$$
\vec e_1=\frac{(1,1,0)}{\sqrt2}
\qquad
\vec e_2=\frac{(-1,1,2)}{\sqrt6}
$$

---

# 6. Autovalores e Diagonalização

## Autovalores e Autovetores:

Uma matriz quadrada $A$ transforma um vetor coluna $\vec v$ no vetor $A\vec v$. Para certos vetores, essa multiplicação tem o mesmo efeito que multiplicar por um escalar. Um vetor não nulo com essa propriedade é um **autovetor** de $A$, e o escalar correspondente é seu **autovalor**:

$$
A\vec v=\lambda\vec v
\qquad \vec v\ne\vec 0
$$

Um autovalor negativo inverte o sentido do vetor. O autovalor zero também é possível: nesse caso, a matriz leva um vetor não nulo ao vetor nulo. Neste capítulo, trabalharemos com matrizes e bases reais.

Considere a matriz

$$
A=\begin{bmatrix}
-3&4\\
-1&2
\end{bmatrix}
$$

O vetor $(1,1)$ é um autovetor de autovalor $1$, pois a multiplicação o preserva:

$$
A\begin{bmatrix}
1\\
1
\end{bmatrix} =\begin{bmatrix}
-3+4\\
-1+2
\end{bmatrix} =\begin{bmatrix}
1\\
1
\end{bmatrix}
$$

## Polinômio Característico:

Para encontrar os autovalores sem conhecer um autovetor de antemão, reescrevemos a equação como um sistema homogêneo:

$$
A\vec v=\lambda\vec v
\quad\Longleftrightarrow\quad
(A-\lambda I)\vec v=\vec 0
$$

O sistema precisa ter uma solução não trivial. Como a matriz $A-\lambda I$ é quadrada, isso ocorre exatamente quando seu determinante é zero. Adotando a convenção $p(\lambda)=\det(A-\lambda I)$, obtemos o **polinômio característico**. Suas raízes são os autovalores.

Para a matriz do exemplo:

$$
\begin{aligned}
p(\lambda)
&=(-3-\lambda)(2-\lambda)+4\\
&=\lambda^2+\lambda-2\\
&=(\lambda-1)(\lambda+2)
\end{aligned}
$$

Os autovalores são $\lambda_1=1$ e $\lambda_2=-2$.

## Autoespaços:

O **autoespaço** $E_\lambda$ é o conjunto de todas as soluções de $(A-\lambda I)\vec v=\vec 0$. Por ser o conjunto de soluções de um sistema homogêneo, ele é um subespaço. Seus elementos não nulos são precisamente os autovetores associados a $\lambda$.

Para $\lambda=1$, procuramos as soluções de

$$
\begin{bmatrix}
-4&4\\
-1&1
\end{bmatrix} \begin{bmatrix}
x\\
y
\end{bmatrix} =\begin{bmatrix}
0\\
0\end{bmatrix}
$$

As duas linhas dão $x=y$. Portanto, $E_1$ é a reta gerada por $(1,1)$. Para $\lambda=-2$, o sistema usa $A+2I$:

$$
\begin{bmatrix}
-1&4\\
-1&4
\end{bmatrix} \begin{bmatrix}x\\
y
\end{bmatrix} =\begin{bmatrix}
0\\
0
\end{bmatrix}
$$

Agora a relação é $x=4y$, e $E_{-2}$ é a reta gerada por $(4,1)$. Escolhendo esse gerador, podemos verificar o efeito do autovalor negativo:

$$
A\begin{bmatrix}
4\\
1
\end{bmatrix} =\begin{bmatrix}
-8\\
-2
\end{bmatrix} =-2\begin{bmatrix}
4\\
1
\end{bmatrix}
$$

## Diagonalização:

Uma **matriz diagonal** tem todas as entradas fora da diagonal principal iguais a zero. Multiplicá-la por um vetor coluna multiplica cada coordenada pela entrada correspondente da diagonal. Uma matriz $A$ é **diagonalizável** quando existe uma base na qual sua ação tem essa forma.

Para diagonalizar uma matriz de ordem $n$, precisamos de $n$ autovetores linearmente independentes. Colocamos esses vetores nas colunas de uma matriz $P$ e seus autovalores, **na mesma ordem**, na diagonal de $D$. No exemplo, os vetores $(1,1)$ e $(4,1)$ são independentes e formam uma base de $\mathbb R^2$. Escolhendo essa ordem:

$$
P=\begin{bmatrix}
1&4\\
1&1
\end{bmatrix}
\qquad
D=\begin{bmatrix}
1&0\\
0&-2
\end{bmatrix}
$$

A primeira coluna de $AP$ é o resultado de aplicar $A$ a $(1,1)$. A segunda é o resultado de aplicar $A$ a $(4,1)$. No produto $PD$, cada coluna de $P$ é multiplicada pelo autovalor que lhe corresponde. Assim, os dois produtos dão a mesma matriz:

$$
AP=PD=\begin{bmatrix}
1&-8\\
1&-2
\end{bmatrix}
$$

Como $P$ é inversível, multiplicar essa igualdade à esquerda por $P^{-1}$ dá $P^{-1}AP=D$. Nessa base, um vetor com coordenadas $(a,b)$ passa a ter coordenadas $(a,-2b)$ depois da aplicação de $A$.

### Multiplicidade e Critério de Diagonalização:

A **multiplicidade algébrica** de um autovalor é o número de vezes que ele aparece como raiz do polinômio característico. A **multiplicidade geométrica** é a dimensão de seu autoespaço. Ela indica quantos autovetores linearmente independentes podemos escolher para aquele autovalor.

Uma matriz real de ordem $n$ é diagonalizável sobre $\mathbb R$ exatamente quando o polinômio característico tem todas as raízes reais e, para cada autovalor, as duas multiplicidades coincidem. Em particular, $n$ autovalores reais distintos já garantem a diagonalização.

Para ver o que acontece com uma raiz repetida, compare as duas matrizes:

$$
B=\begin{bmatrix}
2&0\\
0&2
\end{bmatrix} \qquad C=\begin{bmatrix}
2&1\\
0&2
\end{bmatrix}
$$

Ambas têm polinômio característico $(2-\lambda)^2$. A diferença aparece ao procurar os autovetores:

| Matriz | Soluções para $\lambda=2$ | Multiplicidade geométrica | Diagonalizável? |
| --- | --- | --- | --- |
| $B$ | Todo vetor de $\mathbb R^2$ satisfaz $B\vec v=2\vec v$ | $2$ | Sim |
| $C$ | O sistema exige $y=0$, com $x$ livre | $1$ | Não |

Para $C$, todos os autovetores são múltiplos de $(1,0)$. Por mais que escolhamos dois deles, as colunas de $P$ serão dependentes. É a dimensão do autoespaço que explica por que a diagonalização falha nesse caso.

---

# Apêndice A. Deduções Complementares

As seções deste apêndice seguem os nomes dos capítulos. Cada dedução parte da definição usada no texto principal e chega à propriedade ou fórmula que se deseja justificar.

## 1. Matrizes:

### Propriedades da Transposta:

Transpor uma matriz troca seus índices: a entrada da linha $i$ e coluna $j$ de $A^t$ é $a_{ji}$. Para provar que duas matrizes de mesmo tamanho são iguais, basta comparar suas entradas na mesma posição.

**Transpor duas vezes.** A primeira transposição troca $i$ por $j$ e a segunda desfaz a troca:

$$
[(A^t)^t]_{ij}=(A^t)_{ji}=a_{ij}
$$

**Transpor uma soma ou um produto por escalar.** A soma e a multiplicação por escalar atuam em cada entrada. Selecionar a posição $(j,i)$ antes ou depois da operação dá o mesmo valor:

$$
\begin{aligned}
[(A+B)^t]_{ij}&=a_{ji}+b_{ji}=[A^t+B^t]_{ij}\\
[(\alpha A)^t]_{ij}&=\alpha a_{ji}=[\alpha A^t]_{ij}
\end{aligned}
$$

**Transpor um produto.** Se $A$ tem $n$ colunas e $B$ tem $n$ linhas, a posição $(i,j)$ de $(AB)^t$ vem da linha $j$ de $A$ e da coluna $i$ de $B$. Depois da transposição, essa coluna de $B$ passa a ser a linha $i$ de $B^t$:

$$
\begin{aligned}
[(AB)^t]_{ij}
&=\sum_{k=1}^{n}a_{jk}b_{ki}\\
&=\sum_{k=1}^{n}(B^t)_{ik}(A^t)_{kj}\\
&=[B^tA^t]_{ij}
\end{aligned}
$$

Isso explica a ordem dos fatores em $(AB)^t=B^tA^t$.

## 2. Sistemas Lineares:

### Propriedades da Inversa:

Para verificar que $C$ é a inversa de uma matriz quadrada $A$, podemos conferir os produtos $AC$ e $CA$. Ambos devem resultar na identidade.

**Inverter duas vezes.** As igualdades $AA^{-1}=I$ e $A^{-1}A=I$ também mostram que $A$ é a inversa de $A^{-1}$. Portanto, $(A^{-1})^{-1}=A$.

**Inverter um produto.** Se $A$ e $B$ são inversíveis e têm a mesma ordem, tomamos $C=B^{-1}A^{-1}$. A ordem escolhida permite cancelar primeiro os fatores que ficaram lado a lado:

$$
\begin{aligned}
(AB)C &= A(BB^{-1})A^{-1}=I\\
C(AB) &= B^{-1}(A^{-1}A)B=I
\end{aligned}
$$

Assim, a inversa de $AB$ é $B^{-1}A^{-1}$.

**Inverter a transposta.** Transpondo as duas igualdades que definem a inversa e usando $I^t=I$, obtemos

$$
\begin{aligned}
(AA^{-1})^t&=(A^{-1})^tA^t=I\\
(A^{-1}A)^t&=A^t(A^{-1})^t=I
\end{aligned}
$$

Logo, $(A^{-1})^t$ é a inversa de $A^t$.

### Sinais na Expansão por Cofatores:

Na expansão pela primeira linha, os sinais começam em $+$ e alternam a cada coluna. Em ordem $2$, retirar uma linha e uma coluna deixa um único elemento. Por isso, a expansão já resulta em

$$
\det\begin{bmatrix}
a&b\\
c&d
\end{bmatrix}
=a\,d-b\,c
$$

Em ordem $4$, chamemos de $M_{1j}$ a submatriz de ordem $3$ que sobra ao retirar a primeira linha e a coluna $j$. A mesma regra dá

$$
\begin{aligned}
\det(A)={}&a_{11}\det(M_{11})-a_{12}\det(M_{12})\\
          &+a_{13}\det(M_{13})-a_{14}\det(M_{14})
\end{aligned}
$$

Por exemplo, $M_{12}$ conserva as linhas $2,3,4$ e as colunas $1,3,4$. O sinal negativo vem da posição de $a_{12}$, pois $(-1)^{1+2}=-1$. O determinante da submatriz ainda pode ser positivo, negativo ou zero.

**Por que transpor preserva o determinante?** Na expansão completa, cada produto escolhe exatamente uma entrada de cada linha e de cada coluna. Se a escolha em $A$ associa a linha $i$ à coluna $\sigma(i)$, a escolha correspondente em $A^t$ faz o caminho inverso. Os fatores são os mesmos. O sinal também se conserva: uma permutação e sua inversa têm a mesma paridade, pois desfazer uma sequência de trocas usa as mesmas trocas na ordem inversa. Os termos das duas expansões coincidem, o que dá $\det(A^t)=\det(A)$.

## 3. Vetores:

### Produto Escalar por Coordenadas:

Sejam $\vec v$ e $\vec w$ vetores não nulos e $\theta$ o ângulo entre eles. Quando partem da mesma origem, o terceiro lado do triângulo que formam tem comprimento $\|\vec v-\vec w\|$. Pela lei dos cossenos,

$$
\|\vec v-\vec w\|^2
=\|\vec v\|^2+\|\vec w\|^2
-2\|\vec v\|\,\|\vec w\|\cos\theta
$$

![Dois vetores com origem comum e o vetor diferença entre suas extremidades](images/screenshot014.png)<br>
*Fonte: Elaborado pelo autor (2025).*

Podemos calcular o mesmo comprimento por coordenadas:

$$
\begin{aligned}
\|\vec v-\vec w\|^2
&=\sum_{i=1}^{n}(v_i-w_i)^2\\
&=\|\vec v\|^2+\|\vec w\|^2-2\sum_{i=1}^{n}v_iw_i
\end{aligned}
$$

Igualando os resultados e cancelando os quadrados dos módulos, obtemos as duas expressões para o produto escalar:

$$
\vec v\cdot\vec w
=\sum_{i=1}^{n}v_iw_i
=\|\vec v\|\,\|\vec w\|\cos\theta
$$

### Produto Vetorial:

Na base canônica, $\hat i\times\hat j=\hat k$, $\hat j\times\hat k=\hat i$ e $\hat k\times\hat i=\hat j$ (vetor resultante perpendicular, e de comprimento igual à área do paralelogramo), e $\hat i\times\hat i=\hat j\times\hat j=\hat k\times\hat k=0$. 

> Inverter a ordem troca o sinal, e o produto de um vetor por ele mesmo é nulo.

Ao distribuir o produto de $\vec v=v_1\hat i+v_2\hat j+v_3\hat k$ por $\vec w=w_1\hat i+w_2\hat j+w_3\hat k$:

$$
\begin{aligned}
\vec v\times\vec w &=(v_1\hat i+v_2\hat j+v_3\hat k) \times (w_1\hat i+w_2\hat j+w_3\hat k)\\
&=v_1w_1(\hat i \times \hat i)+v_1w_2(\hat i \times \hat j)+v_1w_3(\hat i \times \hat k)+\\
&+v_2w_1(\hat j \times \hat i)+v_2w_2(\hat j \times \hat j)+v_2w_3(\hat j \times \hat k)\\
&+v_3w_1(\hat k \times \hat i)+v_3w_2(\hat k \times \hat j)+v_3w_3(\hat k \times \hat k)\\
\end{aligned}
$$

Nisso, tem-se que:

$$
\begin{aligned}
&v_1w_1(\vec 0)+v_1w_2(\hat k)+v_1w_3(-\hat j)\\
&+v_2w_1(-\hat k)+v_2w_2(\vec 0)+v_2w_3(\hat i)\\
&+v_3w_1(\hat j)+v_3w_2(-\hat i)+v_3w_3(\vec 0)\\
&=(v_2w_3-v_3w_2)\hat i+(v_3w_1-v_1w_3)\hat j+(v_1w_2-v_2w_1)\hat k
\end{aligned}
$$

Esse resultado é exatamente igual ao determinante da matriz apresentada:

$$
\begin{aligned}
\vec v\times\vec w &=
\det\begin{bmatrix}
\hat i&\hat j&\hat k\\
v_1&v_2&v_3\\
w_1&w_2&w_3
\end{bmatrix}\\
&=(v_2w_3-v_3w_2)\hat i+(v_3w_1-v_1w_3)\hat j+(v_1w_2-v_2w_1)\hat k
\end{aligned}
$$

### Produto Misto:

No **produto misto**, multiplicamos essas componentes por $\vec u = u_1,u_2,u_3$ e somamos. De maneira análoga, o resultado coincide com a expansão pela última linha do determinante

$$
(\vec v\times\vec w)\cdot\vec u \\
\begin{aligned}
&= ((v_2w_3-v_3w_2)\hat i+(v_3w_1-v_1w_3)\hat j+(v_1w_2-v_2w_1)\hat k) \cdot (u_1\hat i+u_2\hat j+u_3\hat k)\\
&= v_1w_2u_3+v_2w_3u_1+v_3w_1u_2-(v_3w_2u_1+v_1w_3u_2+v_2w_1u_3)\\
&= \det\begin{bmatrix}
v_1&v_2&v_3\\
w_1&w_2&w_3\\
u_1&u_2&u_3
\end{bmatrix}
\end{aligned}
$$

## 4. Retas e Planos:

### Distância de um Ponto a uma Reta por Projeção:

Considere uma reta que passa por $P_0$ com vetor diretor $\vec v\ne\vec 0$. Para medir a distância de $Q$ à reta, decompomos $\vec w=\overrightarrow{P_0Q}$ em uma parte paralela e outra perpendicular a $\vec v$. A parte perpendicular é $\vec w-\text{proj}_{\vec v}\vec w$, e seu comprimento é a distância procurada.

Para $Q\ne P_0$, seja $\theta$ o ângulo entre $\vec w$ e $\vec v$. Pelo teorema de Pitágoras,

$$
\begin{aligned}
d(Q,r)^2
&=\|\vec w\|^2-\|\text{proj}_{\vec v}\vec w\|^2\\
&=\|\vec w\|^2(1-\cos^2\theta)\\
&=\|\vec w\|^2\sin^2\theta
\end{aligned}
$$

Como $\|\vec v\times\vec w\|=\|\vec v\|\,\|\vec w\|\sin\theta$, recuperamos a expressão usada no capítulo. Ela também dá zero quando $Q=P_0$:

$$
d(Q,r)=\frac{\|\vec v\times\vec w\|}{\|\vec v\|}
$$

## 6. Autovalores e Diagonalização:

### Diagonalização por Colunas:

Em ordem $2$, escreva $P$ com colunas $\vec p_1,\vec p_2$ e tome $D$ diagonal, com entradas $\lambda_1,\lambda_2$. Multiplicar $P$ à esquerda por $A$ aplica $A$ a cada coluna. Multiplicar $P$ à direita por $D$ multiplica cada coluna pelo escalar correspondente:

$$
\begin{aligned}
AP&=\begin{bmatrix}A\vec p_1&A\vec p_2\end{bmatrix}\\
PD&=\begin{bmatrix}\lambda_1\vec p_1&\lambda_2\vec p_2\end{bmatrix}
\end{aligned}
$$

Para ver a primeira igualdade por entradas, escreva $\vec p_1=(x_1,y_1)$ como vetor coluna e:

$$
A=\begin{bmatrix}a&b\\
c&d
\end{bmatrix}
$$

A igualdade das primeiras colunas equivale ao sistema:

$$
\begin{cases}
ax_1+by_1=\lambda_1 x_1\\
cx_1+dy_1=\lambda_1 y_1
\end{cases}
$$

Esse é precisamente o sistema $A\vec p_1=\lambda_1\vec p_1$. O mesmo vale para a segunda coluna. Se os autovetores formam uma base, $P$ é inversível e podemos passar de $AP=PD$ para $P^{-1}AP=D$. O argumento vale em qualquer ordem, uma coluna por vez.

---

# Apêndice B. Seções Cônicas

Uma superfície cônica de duas folhas pode ser cortada por um plano. Conforme a inclinação do corte, a curva obtida pode ser uma **parábola**, uma **elipse** ou uma **hipérbole**. Vamos descrever essas curvas no plano pelas distâncias de um ponto variável $P$ a elementos fixos.

![Cortes do cone](images/screenshot015.png)<br>
*Fonte: SANTOS, Reginaldo J. Um Curso de Geometria Analítica e Álgebra Linear, 2009, p. 438, 445, 451.*

## Parábola:

Uma **parábola** é o conjunto dos pontos que estão à mesma distância de um ponto fixo $F$, o **foco**, e de uma reta fixa $d$, a **diretriz**, com $F$ fora da reta. A distância de $P$ à diretriz é medida perpendicularmente a ela. O **vértice** fica a meio caminho entre o foco e a diretriz, sobre o eixo de simetria.

![Parábola com vértice deslocado e segmentos de mesmo comprimento do ponto P ao foco e à diretriz](images/screenshot016.png)<br>
*Fonte: Elaborado pelo autor (2025).*

Para deduzir a equação, coloque o vértice na origem, o foco em $(0,p)$ e a diretriz em $y=-p$, com $p\ne0$. Para um ponto qualquer $P=(x,y)$ da parábola, a condição $d(P,F)=d(P,d)$ dá

$$
\begin{aligned}
\sqrt{x^2+(y-p)^2}&=|y+p|\\
x^2+(y-p)^2&=(y+p)^2\\
x^2&=4py
\end{aligned}
$$

O sinal de $p$ indica o sentido da abertura. Com vértice $V=(h,k)$, as duas orientações ficam:

| Eixo de simetria | Equação | Foco | Diretriz |
| --- | --- | --- | --- |
| Vertical | $(x-h)^2=4p(y-k)$ | $(h,k+p)$ | $y=k-p$ |
| Horizontal | $(y-k)^2=4p(x-h)$ | $(h+p,k)$ | $x=h-p$ |

Por exemplo, a parábola da figura tem $V=(2,1)$ e $p=1/2$. Sua equação é $(x-2)^2=2(y-1)$. O foco fica meia unidade acima do vértice, em $(2,3/2)$, e a diretriz fica meia unidade abaixo, em $y=1/2$.

## Elipse:

Uma **elipse** é o conjunto dos pontos para os quais a **soma das distâncias** a dois focos é constante. Escrevemos essa soma como $2a$. Se os focos são distintos e estão a uma distância $2c$ um do outro, a elipse não degenerada exige $a>c$. O centro é o ponto médio entre os focos.

![Elipse de eixo maior horizontal com as duas distâncias do ponto P aos focos](images/screenshot017.png)<br>
*Fonte: Elaborado pelo autor (2025).*

Tome $F_1=(-c,0)$ e $F_2=(c,0)$. Para encurtar a conta, chame as distâncias de $r_1=d(P,F_1)$ e $r_2=d(P,F_2)$. A diferença entre seus quadrados é

$$
r_1^2-r_2^2=(x+c)^2-(x-c)^2=4cx
$$

Como $r_1+r_2=2a$, fatorar a diferença de quadrados dá $r_1-r_2=2cx/a$. Subtraindo essa última igualdade da soma, obtemos $r_2=a-cx/a$. Agora basta usar a distância ao foco direito:

$$
\begin{aligned}
(x-c)^2+y^2&=\left(a-\frac{cx}{a}\right)^2\\
\frac{a^2-c^2}{a^2}x^2+y^2&=a^2-c^2
\end{aligned}
$$

Definindo $b^2=a^2-c^2$ e dividindo por $b^2$, obtemos a equação canônica:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

Os números $a$ e $b$ são os comprimentos dos semieixos maior e menor. Na figura, $a=3$ e $b=2$, de modo que $c=\sqrt5$. Os focos ficam **entre os vértices** do eixo maior. Quando $c=0$, os focos coincidem e a elipse é uma circunferência.

Para centro $(h,k)$, o denominador $a^2$ acompanha a coordenada do eixo maior:

| Eixo maior | Equação | Focos |
| --- | --- | --- |
| Horizontal | $\dfrac{(x-h)^2}{a^2}+\dfrac{(y-k)^2}{b^2}=1$ | $(h\pm c,k)$ |
| Vertical | $\dfrac{(y-k)^2}{a^2}+\dfrac{(x-h)^2}{b^2}=1$ | $(h,k\pm c)$ |

## Hipérbole:

Uma **hipérbole** é o conjunto dos pontos para os quais o **valor absoluto da diferença das distâncias** a dois focos é constante. Se essa constante é $2a$ e a distância entre os focos é $2c$, a hipérbole não degenerada exige $0<a<c$. Há dois ramos, cada um mais próximo de um dos focos.

![Dois ramos da hipérbole e distâncias de um ponto do ramo direito aos focos](images/screenshot018.png)<br>
*Fonte: Elaborado pelo autor (2025).*

Coloque novamente os focos em $(-c,0)$ e $(c,0)$ e use $r_1,r_2$ para as respectivas distâncias. No ramo direito, $r_1-r_2=2a$. Como ainda vale $r_1^2-r_2^2=4cx$, a fatoração agora fornece a **soma** das distâncias: $r_1+r_2=2cx/a$. Subtraindo as duas relações, obtemos $r_2=cx/a-a$. Logo,

$$
\begin{aligned}
(x-c)^2+y^2&=\left(\frac{cx}{a}-a\right)^2\\
\frac{c^2-a^2}{a^2}x^2-y^2&=c^2-a^2
\end{aligned}
$$

Agora $b^2=c^2-a^2$ é positivo. Dividindo por $b^2$, chegamos à equação dos dois ramos. A simetria em $x$ recupera o ramo esquerdo:

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

Na forma horizontal, os vértices estão em $(\pm a,0)$ e os focos em $(\pm c,0)$. Como $c>a$, cada foco fica **além do vértice** do seu ramo. Para um centro $(h,k)$, o termo com sinal positivo identifica a direção em que os ramos se abrem:

| Abertura dos ramos | Equação | Focos |
| --- | --- | --- |
| Esquerda e direita | $\dfrac{(x-h)^2}{a^2}-\dfrac{(y-k)^2}{b^2}=1$ | $(h\pm c,k)$ |
| Para baixo e para cima | $\dfrac{(y-k)^2}{a^2}-\dfrac{(x-h)^2}{b^2}=1$ | $(h,k\pm c)$ |

Por exemplo, em $y^2/9-x^2/16=1$, o termo positivo contém $y$, então os ramos se abrem na vertical. Como $a=3$, $b=4$ e $c=\sqrt{9+16}=5$, os vértices ficam em $(0,\pm3)$ e os focos em $(0,\pm5)$.

---

# Fontes

- SANTOS, Reginaldo J. *Um Curso de Geometria Analítica e Álgebra Linear*. Belo Horizonte: Imprensa Universitária da UFMG, 2009.
- MORAIS, Ricardo Saldanha de. *Geometria Analítica e Álgebra Linear*. Disciplina do curso de Engenharia de Computação, CEFET-MG, 2024.
