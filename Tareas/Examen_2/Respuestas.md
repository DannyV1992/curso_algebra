# Examen final — Ecuaciones diferenciales: interpretar, clasificar, resolver y aplicar a la IA

**Curso:** BCD3103 Álgebra Lineal y Ecuaciones Diferenciales · Lead University

**Fuente:** `Examen_Final_Ecuaciones_Diferenciales.pdf` (5 ejercicios, 100 puntos)

## Fórmulas usadas

| Concepto | Fórmula |
|---|---|
| EDO lineal de primer orden | $`y'+p(t)\,y=q(t)`$, con factor integrante $`\mu=e^{\int p\,dt}`$ |
| Separable | $`\dfrac{dy}{dt}=g(t)\,h(y)\ \Rightarrow\ \int\dfrac{dy}{h(y)}=\int g(t)\,dt`$ |
| Enfriamiento de Newton | $`T'=-k\,(T-T_a)`$, solución $`T(t)=T_a+(T_0-T_a)\,e^{-kt}`$ |
| Logístico | $`P'=rP\left(1-\dfrac{P}{K}\right)`$ |
| Equilibrio y estabilidad | $`f(y^*)=0`$; estable si $`f'(y^*)<0`$, inestable si $`f'(y^*)>0`$ |
| Euler | $`y_{n+1}=y_n+h\,f(t_n,y_n)`$ |
| Descenso de gradiente | $`\theta_{n+1}=\theta_n-\eta\,\nabla L(\theta_n)`$ |

---

## Ejercicio 1 — Qué es una ecuación diferencial (20 pts)

### (a) Qué es una ecuación diferencial y qué significa $y'=dy/dt$

Una **ecuación diferencial** es una ecuación cuya incógnita es una **función** (no un número) y que relaciona esa función con sus derivadas. En una ecuación como $2x+3=11$ se busca un número; en una ecuación diferencial se busca la función completa $y(t)$ que cumple la regla de cambio para todo $t$.

La derivada $y'=dy/dt$ es la **razón de cambio** instantánea: cuánto cambia $y$ por cada unidad que avanza $t$ (la pendiente de la tangente a la curva). La $d$ indica un cambio infinitamente pequeño, a diferencia de $\Delta$, que es un cambio finito.

**Ejemplo cotidiano: el saldo de una cuenta de ahorros.**

```math
\frac{dy}{dt}=0{,}05\,y
```

- $y(t)$: saldo de la cuenta, en colones, $t$ meses después de abrirla.
- $t$: tiempo, en meses (variable independiente).
- En palabras: **el saldo crece cada mes a un ritmo igual al 5 % de lo que ya hay en la cuenta**. Cuanto más dinero hay, más rápido crece. No dice cuánto vale el saldo, solo cómo cambia, y resolverla permite reconstruir el saldo en cualquier mes.

### (b) Solución general, solución particular, constante $C$ y condición inicial

- La solución de una ecuación diferencial es una **función** $y(t)$ que, al derivarla y sustituirla en la ecuación, hace que ambos lados sean iguales para todo $t$.
- La **solución general** es la familia completa de funciones que cumplen la ecuación, y trae una constante $C$ arbitraria. Por ejemplo, para $y'=-2y$ es $y=C\,e^{-2t}$: una curva distinta por cada valor de $C$.
- La **solución particular** es una sola curva de esa familia, la que cumple además una condición dada.
- **Por qué aparece $C$:** derivar pierde información, porque la derivada de una constante es cero. Por ejemplo, $t^2+3$ y $t^2-7$ tienen la misma derivada $2t$. Al resolver se hace el camino inverso (integrar), y no hay forma de saber qué constante había, así que queda como $C$:

```math
\int 2t\,dt=t^2+C
```

- **Papel de la condición inicial:** es el valor de la función en un instante conocido, $y(t_0)=y_0$. Se sustituye en la solución general y fija el valor de $C$, es decir, elige cuál de las infinitas curvas es la que describe el caso real. Ejemplo: si $y(0)=3$ en $y=C\,e^{-2t}$, entonces $C=3$ y la solución particular es $y=3e^{-2t}$. Una ecuación diferencial junto con su condición inicial forma un **problema de valor inicial** (PVI).

---

## Ejercicio 2 — Leer un modelo sin resolverlo (20 pts)

### (a) Población de peces: $P'=0{,}5\,P\,(1-P/200)$

Es un modelo **logístico** $`P'=rP(1-P/K)`$ con $r=0{,}5$ y $K=200$.

**Qué representan los números y el factor:**

- $0{,}5$ es la **tasa de crecimiento** $r$ (por año): la rapidez relativa con la que crece la población cuando hay espacio y alimento de sobra (50 % anual).
- $200$ es la **capacidad de carga** $K$: el número máximo de peces que el lago puede sostener.
- El factor $(1-P/200)$ es el **freno**: vale casi $1$ si $P$ es pequeña (no frena), disminuye a medida que $P$ se acerca a $200$, vale $0$ en $P=200$ (se detiene el crecimiento) y es negativo si $P>200$ (la población disminuye).

**Qué ocurre en cada caso:**

| Valor de $P$ | Factor $(1-P/200)$ | $P'$ | Interpretación |
|---|---|---|---|
| $P$ muy pequeña | $\approx1$ | $\approx0{,}5\,P>0$ | Crecimiento casi exponencial, sin freno |
| $P=200$ | $0$ | $0$ | No cambia: la población se mantiene en $200$ |
| $P=300$ | $1-1{,}5=-0{,}5$ | $0{,}5\cdot300\cdot(-0{,}5)=-75$ | Hay más peces de los que el lago sostiene: baja unos 75 peces por año hacia $200$ |

**Equilibrios y estabilidad.** Se resuelve $f(P)=0$ con $f(P)=0{,}5\,P\,(1-P/200)$:

```math
0{,}5\,P\left(1-\frac{P}{200}\right)=0\ \Rightarrow\ P^*=0\quad\text{o}\quad P^*=200
```

La derivada es:

```math
f'(P)=0{,}5\left(1-\frac{2P}{200}\right)=0{,}5\left(1-\frac{P}{100}\right)
```

- $P^*=0$: $f'(0)=0{,}5>0$, **inestable**. Una población pequeña, aunque sea de un solo pez, crece y se aleja de $0$.
- $P^*=200$: $f'(200)=0{,}5\,(1-2)=-0{,}5<0$, **estable**. Si $P$ se aparta un poco de $200$ (por arriba o por abajo), la población vuelve a $200$.

Conclusión: el equilibrio estable es $P=200$; con cualquier población inicial positiva, el lago termina con 200 peces.

### (b) Epidemia SIR con $N=1000$

**Qué representa cada curva:**

- **S (azul, sólida):** susceptibles, personas que aún pueden contagiarse. Solo baja, porque nadie vuelve a ser susceptible; empieza cerca de $1000$ y termina en un valor pequeño (unas 60 personas que nunca se contagian).
- **I (naranja, sólida):** infectados activos en cada día.
- **R (verde, discontinua):** recuperados. Solo sube y se estabiliza cerca de $940$, que es el total de personas que pasaron por la enfermedad.
- En todo momento $S+I+R=N=1000$: nadie entra ni sale, solo cambia de grupo.

**Por qué I primero sube y después baja.** Su ecuación es una competencia entre dos flujos:

```math
I'=\underbrace{\beta\,\frac{S\,I}{N}}_{\text{nuevos contagios}}-\underbrace{\gamma\,I}_{\text{recuperaciones}}=I\left(\beta\,\frac{S}{N}-\gamma\right)
```

Al inicio hay muchos susceptibles, entonces $\beta S/N>\gamma$, los contagios superan a las recuperaciones y $I'>0$: los infectados suben. Pero cada contagio saca a una persona de $S$, así que $S$ disminuye y los contagios se frenan, mientras que las recuperaciones ($\gamma I$) siguen siendo proporcionales a $I$. En algún momento el factor entre paréntesis cambia de signo y $I'<0$: los infectados bajan, porque quedan pocos susceptibles a quienes contagiar.

**Valor de $I'$ en el pico.** En el máximo de la curva la pendiente es cero:

```math
I'=0\ \Rightarrow\ \beta\,\frac{S}{N}=\gamma\ \Rightarrow\ \frac{S}{N}=\frac{\gamma}{\beta}
```

En la figura, el pico ocurre hacia el día $38$–$40$ con unos $300$ infectados. Significa que, a partir de ese día, cada infectado contagia en promedio a menos de una persona: los nuevos contagios ya no alcanzan a reponer las recuperaciones. Es el punto en que la epidemia empieza a retroceder, porque la cantidad de susceptibles bajó lo suficiente (cerca de un tercio de la población, lo que sugiere $\beta/\gamma\approx3$ según la figura). El pico marca el cambio de una epidemia que crece a una que decrece, pero **no** el final: todavía hay unos $300$ infectados.

**Efecto de una medida de distanciamiento que reduce $\beta$.** $\beta$ es la tasa de contagio (qué tan seguido los contactos entre S e I producen un contagio). Si baja:

- Los nuevos contagios $\beta SI/N$ son menores para los mismos $S$ e $I$, y el factor $\beta S/N-\gamma$ es menos positivo; por eso **I crece más lentamente**.
- La curva de infectados resulta **más baja y más ancha**, y el pico llega **más tarde**: es «aplanar la curva». Esto evita saturar los hospitales aunque la enfermedad dure más.
- Termina contagiándose menos gente en total (más susceptibles quedan sin infectarse).
- Si $\beta$ bajara por debajo de $\gamma$, entonces $\beta S/N-\gamma<0$ desde el inicio y $I$ solo disminuiría: no habría epidemia.

---

## Ejercicio 3 — Clasificar y resolver (20 pts)

### (a) Clasificación (8 pts)

Criterios: **ordinaria** si la función depende de una sola variable (derivadas $d$); **parcial** si depende de varias (derivadas $\partial$). El **orden** es la derivada más alta. Es **lineal** si $y$ y sus derivadas aparecen solo a la primera potencia y sin multiplicarse entre sí ni dentro de otra función.

| | Ecuación | ¿Ordinaria o parcial? | Orden | ¿Lineal o no lineal? |
|---|---|---|---|---|
| 1 | $y'+3y=e^{-t}$ | Ordinaria | 1 | Lineal |
| 2 | $y''+4y'+\mathrm{sen}(y)=0$ | Ordinaria | 2 | No lineal |
| 3 | $\partial u/\partial t=2\,\partial^2u/\partial x^2$ | Parcial | 2 | Lineal |
| 4 | $(y')^2+y=t$ | Ordinaria | 1 | No lineal |

Justificación:

1. Solo hay $y$ y $y'$ a la primera potencia; $e^{-t}$ depende solo de $t$ y es el término independiente.
2. La mayor derivada es $y''$. El término $\mathrm{sen}(y)$ aplica una función no lineal a $y$.
3. La incógnita $u(x,t)$ depende de dos variables (ecuación del calor). La derivada más alta es $\partial^2u/\partial x^2$, de orden 2, y $u$ aparece linealmente.
4. La mayor derivada es $y'$ (orden 1), pero está elevada al cuadrado, lo que la vuelve no lineal.

### (b) PVI: $\dfrac{dy}{dt}=2ty,\quad y(0)=3$ (12 pts)

**Método:** separación de variables, porque el lado derecho es un producto $g(t)\,h(y)$ con $g(t)=2t$ y $h(y)=y$.

**Paso 1. Separar** (cada variable con su diferencial, suponiendo $y\neq0$):

```math
\frac{dy}{y}=2t\,dt
```

**Paso 2. Integrar** cada lado respecto a su propia variable:

```math
\int\frac{dy}{y}=\int 2t\,dt\ \Rightarrow\ \ln|y|=t^2+c
```

**Paso 3. Despejar $y$** aplicando exponencial a ambos lados:

```math
|y|=e^{t^2+c}=e^{c}\,e^{t^2}\ \Rightarrow\ y=C\,e^{t^2},\qquad C=\pm e^{c}
```

(Al dividir por $y$ se perdía la solución $y=0$, que corresponde a $C=0$; así queda incluida en la familia.) Esta es la **solución general**.

**Paso 4. Usar la condición inicial** $y(0)=3$:

```math
y(0)=C\,e^{0}=C=3
```

**Solución particular:**

```math
\boxed{y(t)=3\,e^{t^2}}
```

**Verificación derivando:**

```math
y'(t)=3\,e^{t^2}\cdot2t=2t\cdot\underbrace{3\,e^{t^2}}_{y}=2t\,y\ \checkmark
```

```math
y(0)=3\,e^{0}=3\ \checkmark
```

---

## Ejercicio 4 — Un refresco en el refrigerador (20 pts)

**Datos:** $T(0)=24\ ^\circ\mathrm{C}$, temperatura del refrigerador $T_a=4\ ^\circ\mathrm{C}$, $T(10)=14\ ^\circ\mathrm{C}$, $t$ en minutos. Se pide el tiempo $t$ para el que $T=6\ ^\circ\mathrm{C}$.

### Problema de valor inicial

Según la ley de Newton, la rapidez de cambio de $T$ es proporcional a la diferencia con el refrigerador:

```math
\frac{dT}{dt}=-k\,(T-4),\qquad T(0)=24,\qquad k>0
```

### Solución $T(t)$

Cambio de variable $u=T-4$. Como $4$ es constante, $u'=T'$, y la ecuación queda $u'=-k\,u$, un decaimiento exponencial. Con $u(0)=24-4=20$:

```math
u(t)=20\,e^{-kt}\ \Rightarrow\ T(t)=4+20\,e^{-kt}
```

### Valor de $k$

Se usa el dato $T(10)=14$:

```math
14=4+20\,e^{-10k}\ \Rightarrow\ 10=20\,e^{-10k}\ \Rightarrow\ e^{-10k}=\frac12
```

Aplicando $\ln$ a ambos lados:

```math
-10k=\ln\frac12=-\ln2\ \Rightarrow\ k=\frac{\ln2}{10}\approx\frac{0{,}693}{10}=0{,}0693\ \text{min}^{-1}
```

**Significado de $k$:** es la rapidez con que el refresco intercambia calor con el refrigerador. Cada minuto, la diferencia de temperatura con el refrigerador disminuye alrededor del $6{,}9\ \%$ de su valor. Equivalentemente, la diferencia se reduce a la mitad cada $\ln2/k=10$ minutos (de $20$ a $10$ °C en los primeros $10$ minutos).

Con $k$ sustituido, la solución queda:

```math
T(t)=4+20\,e^{-(\ln2/10)\,t}=4+20\cdot2^{-t/10}
```

### Tiempo para llegar a $6\ ^\circ\mathrm{C}$

```math
6=4+20\,e^{-kt}\ \Rightarrow\ 2=20\,e^{-kt}\ \Rightarrow\ e^{-kt}=\frac1{10}
```

Se aplica $\ln$ y se usa $\ln(1/x)=-\ln x$:

```math
-kt=\ln\frac1{10}=-\ln10\ \Rightarrow\ t=\frac{\ln10}{k}=\frac{10\,\ln10}{\ln2}
```

```math
t=\frac{10\cdot2{,}303}{0{,}693}\approx33{,}2\ \text{min}
```

Con más cifras ($\ln10=2{,}302585$ y $\ln2=0{,}693147$) resulta $t=33{,}22$ min; con las aproximaciones de la hoja de fórmulas ($2{,}303$ y $0{,}693$) sale $33{,}23$ min. La diferencia es solo de redondeo.

```math
\boxed{t\approx33{,}22\ \text{minutos}}
```

**Verificación:**

- En $t=10$: $T=4+20\cdot2^{-1}=14$ ✓ (dato del enunciado).
- En $t=20$: $T=4+20\cdot2^{-2}=9$; en $t=30$: $T=4+20\cdot2^{-3}=6{,}5$. Como $6{,}5>6$, el refresco llega a $6\ ^\circ\mathrm{C}$ poco después de los $30$ min ✓.
- En $t=33{,}22$: $T=4+20\cdot2^{-3{,}322}=4+20\cdot0{,}1=6$ ✓.

---

## Ejercicio 5 — Descenso de gradiente: ¿dónde están las ecuaciones diferenciales? (20 pts)

**Cómo funciona el descenso de gradiente.** Entrenar una red es buscar los parámetros $\theta$ que minimicen la pérdida $L(\theta)$, que mide qué tan mal predice el modelo. El **gradiente** $\nabla L(\theta)$ es el vector de derivadas parciales de $L$: apunta en la dirección en que la pérdida **sube más rápido**, y su tamaño dice qué tan empinado es el terreno en ese punto. Por eso se avanza en sentido contrario, con la regla

```math
\theta_{n+1}=\theta_n-\eta\,\nabla L(\theta_n)
```

La **tasa de aprendizaje** $\eta$ es el tamaño del paso: cuánto se avanza cuesta abajo en cada iteración. Un paso muy pequeño hace el entrenamiento lento; uno demasiado grande puede pasarse del mínimo e incluso empeorar la pérdida.

**Dónde intervienen las ecuaciones diferenciales.** Si se imagina que los parámetros se mueven de forma continua en el tiempo, $\theta(t)$, la regla se convierte en el **flujo de gradiente**:

```math
\theta'=-\nabla L(\theta)
```

La regla discreta es exactamente el **método de Euler** de esta ecuación diferencial. Euler dice $y_{n+1}=y_n+h\,f(t_n,y_n)$; aquí $y=\theta$ y $f=-\nabla L(\theta)$, así que:

```math
\theta_{n+1}=\theta_n+h\,\bigl(-\nabla L(\theta_n)\bigr)=\theta_n-h\,\nabla L(\theta_n)
```

Es la regla del descenso de gradiente con $\eta=h$. Por lo tanto, **$\eta$ representa el tamaño del paso de tiempo $h$** de Euler: cada iteración avanza un intervalo $\eta$ a lo largo de la trayectoria continua $\theta(t)$, que es lo que el método aproxima con segmentos rectos.

**Qué dice la ecuación del ejemplo.** Con $L=\tfrac12(\theta_1^2+10\,\theta_2^2)$ y $\nabla L=(\theta_1,10\,\theta_2)$:

```math
\theta_1'=-\theta_1,\qquad\theta_2'=-10\,\theta_2
```

Son dos decaimientos exponenciales independientes, con solución

```math
\theta_1(t)=\theta_1(0)\,e^{-t},\qquad\theta_2(t)=\theta_2(0)\,e^{-10t}
```

- **El signo menos:** hace que cada parámetro se mueva hacia $0$, en sentido opuesto al gradiente (cuesta abajo). Con signo positivo los parámetros se alejarían del mínimo y la pérdida aumentaría.
- **Los coeficientes $1$ y $10$:** son la rapidez con que cada parámetro se acerca a su valor final, y reflejan qué tan empinada es la pérdida en cada dirección ($L$ es diez veces más empinada en $\theta_2$ que en $\theta_1$). La constante de tiempo es $1/1=1$ para $\theta_1$ y $1/10=0{,}1$ para $\theta_2$.
- **Hacia dónde se mueven:** ambos tienden a $0$ cuando $t\to\infty$, que es el mínimo de $L$ (allí $\nabla L=0$, un equilibrio estable de la ecuación).
- **Cuál llega antes:** $\theta_2$, porque decae diez veces más rápido ($e^{-10t}$ frente a $e^{-t}$). Por ejemplo, $\theta_2$ se reduce a la mitad en $\ln2/10\approx0{,}07$ y $\theta_1$ en $\ln2\approx0{,}69$.

**Qué ocurre si $\eta$ es demasiado grande ($\eta=0{,}25$).** Al aplicar Euler a $\theta_2'=-10\,\theta_2$:

```math
\theta_{2,n+1}=\theta_{2,n}-\eta\cdot10\,\theta_{2,n}=(1-10\,\eta)\,\theta_{2,n}
```

Con $\eta=0{,}25$ el factor es $1-10\cdot0{,}25=-1{,}5$. Partiendo de $\theta_{2,0}=1$:

```math
1,\ -1{,}5,\ 2{,}25,\ -3{,}375,\ 5{,}06,\ \dots
```

El signo se alterna y el valor absoluto se multiplica por $1{,}5$ en cada paso: **el método diverge** (oscila y se aleja del mínimo), aunque la solución continua $\theta_2(t)=e^{-10t}$ decae suavemente a $0$. Mientras tanto, $\theta_1$ usa el factor $1-0{,}25=0{,}75$ y sí converge. En general, la iteración converge solo si $|1-10\eta|<1$, es decir, $0<\eta<0{,}2$ (y sin oscilar si $\eta<0{,}1$).

**Conclusión:** $\eta$ no se puede elegir libremente; está limitada por la dirección **más empinada** ($\theta_2$, coeficiente $10$): $\eta<2/10=0{,}2$. Un $\eta$ demasiado grande hace inestable el método de Euler y el entrenamiento diverge; uno demasiado pequeño es estable pero lento, sobre todo en la dirección menos empinada ($\theta_1$, factor $1-\eta$ cercano a $1$). Por eso la tasa de aprendizaje es un compromiso entre velocidad y estabilidad.
