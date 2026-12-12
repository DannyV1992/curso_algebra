# Clase 12 — Ecuaciones diferenciales para IA: fundamentos y primer orden

**Curso:** BCD3103 Álgebra Lineal y Ecuaciones Diferenciales · Ingeniería en Ciencia de Datos, Lead University

**Semana:** 12

**Material fuente:** transcripción de la sesión (1 h 42 min) y `7 - Introducción a las ecuaciones diferenciales para IA.pdf` (94 diapositivas, noviembre de 2026, en `Clases/PDFs/`).

**Cobertura del PDF:** Parcial: diapositivas 1 a 42 de 94 (hasta «Modelos clásicos de primer orden», fin del bloque B). Las diapositivas 43 a 94 (bloque C, segundo orden y sistemas; bloque D, métodos numéricos; bloque E, aplicaciones en IA) quedan para la última clase. El bloque A (diapositivas 4 a 22) ya se había presentado en una sesión anterior y se repasó rápido: lo que la transcripción no menciona (clasificación, linealidad, existencia y unicidad, verificación paso a paso, Δ frente a d, variable frente a parámetro) sale solo del PDF y va breve.

**Nota sobre las fuentes:** la transcripción es automática y tiene términos mal reconocidos (p. ej. «la guía» por IA, «Euler» por la constante $e$, «Ln(3,5) / 1.0» por $`\ln 3{,}5/0{,}1`$); se corrigieron con el PDF. Tres frases de la sesión eran incorrectas y se anotan corregidas: (1) quien mide el área bajo la curva es la **integral**, no la derivada; (2) en una función, cada $x$ tiene **un solo** $y$, pero un mismo $y$ sí puede venir de varios $x$ (p. ej. $`x^2`$); (3) en el factor integrante, el lado izquierdo multiplicado por $\mu$ es la derivada del producto $(\mu y)'$ (la transcripción dice «mu por y al cuadrado»).

**Contexto.** Repaso y avance de ecuaciones diferenciales de primer orden, con foco en para qué sirven a un científico de datos. En una ecuación del colegio se busca un **número** ($x$, $y$); en una ecuación diferencial se busca una **función** que explique un comportamiento. Por eso sirven para modelar sistemas (biológicos, ecológicos, físicos, financieros) y están detrás del entrenamiento de las redes neuronales. El PDF se organiza en cinco bloques: A fundamentos, B primer orden, C segundo orden y sistemas, D métodos numéricos y E aplicaciones en IA.

---

## 1. Por qué importan (diapositivas 2–3)

- **Entrenar un modelo:** el descenso del gradiente busca un **mínimo local** del error; es una dinámica en el espacio de parámetros. Sin derivar no hay forma de mejorar una red.
- **Redes continuas:** en ResNets y Neural ODE la profundidad actúa como tiempo.
- **Física y generación:** las PINN y los modelos de difusión integran ecuaciones diferenciales.
- **Sistemas.** Una IA puede dibujar el diagrama de un agente, pero inventa cualquier cosa si no hay criterio. Quien analiza el producto, los casos y la evidencia y **modela un sistema** (logística, ventas, una plataforma) es quien marca la diferencia; vale tanto para emprendedores como para ingenieros.
- **Finanzas y riesgo.** Los modelos de aprobación de crédito, seguros y apalancamiento (el trabajo de un actuario o de un científico de datos en el sector financiero) describen cómo cambia en el tiempo un pago, una deuda o un riesgo, y eso se modela con ecuaciones diferenciales.

---

## 2. Bloque A — Fundamentos (diapositivas 4–22)

### 2.1 Qué es una ecuación diferencial (diapositivas 5–8)

- Relaciona una función desconocida con sus derivadas: $`\dfrac{dy}{dt}=-k\ y`$. La **incógnita** es la función $y(t)$; el dato es cómo cambia (la derivada); la **solución** es una función que cumple la ecuación para todo $t$.
- **Leer en voz alta** obliga a decir qué cambia, respecto a qué y de qué depende: $`y'=t-y`$ se lee «$y$ prima es $t$ menos $y$»; $`mx''+cx'+kx=0`$ expresa fuerzas que se equilibran (inercia, fricción, resorte).

| Elemento | Qué es | En $`dy/dt=-k\ y`$ |
|----------|--------|--------------------|
| Variable independiente | Eje sobre el que se avanza; se elige dónde mirar | $t$ |
| Función incógnita | Lo que se busca; depende de $t$ | $y(t)$ |
| Parámetro | Número fijo del sistema; se mide o se estima | $k$ |
| Constante de integración | Aparece al integrar; elige una curva de la familia | $C$ |
| Condición inicial | Valor de $y$ en un instante conocido | $`y(0)=y_0`$ |

### 2.2 La derivada y sus notaciones (diapositivas 9–14)

- La derivada es la **razón de cambio**: la pendiente exacta de la tangente. Ejemplo: modelar cuánto dinero se acumula invirtiendo una cantidad fija al mes; derivar da cuánto aumenta por unidad de tiempo, y derivar otra vez da cómo cambia ese aumento. La regla de la cadena, $`\frac{d}{dt}f(g(t))=f'(g(t))\ g'(t)`$, es la base de la retropropagación.
- **Qué significa la $d$:** viene de «diferencial», un cambio tan pequeño que tiende a cero. $`\Delta y/\Delta t`$ es una pendiente promedio; al achicar $`\Delta t`$ se obtiene la pendiente exacta:

```math
\frac{dy}{dt}=\lim_{\Delta t\to0}\frac{\Delta y}{\Delta t}
```

  Para $y=t^2$ en $t=1$, el cociente vale $3,\ 2{,}5,\ 2{,}1,\ 2{,}01,\ 2{,}001$ con $`\Delta t=1,\ 0{,}5,\ 0{,}1,\ 0{,}01,\ 0{,}001`$ y se acerca a $2$, que es $`\frac{d}{dt}t^2`$ evaluada en $t=1$.
- **Cuatro notaciones para la misma derivada** (todas dicen cuánto cambia $y$ por cada unidad de $t$):

| Notación | Nombre | Cuándo se usa |
|----------|--------|---------------|
| $`dy/dt`$ | Leibniz | Muestra la variable y las unidades; la habitual en modelos |
| $`y'`$ | Lagrange | Compacta; sirve para ecuaciones largas |
| $`\dot y`$ | Newton | Derivada respecto al tiempo; mecánica y control |
| $`Dy`$ | Operador | Trata la derivada como operación; útil en segundo orden |

- $`d^2y/dt^2=\frac{d}{dt}\left(\frac{dy}{dt}\right)`$ es la derivada de la derivada: el 2 cuenta cuántas veces se deriva, no es un cuadrado. Posición, velocidad y aceleración son $y$, $y'$ y $y''$.
- **$d$ frente a $\partial$:** con una sola variable ($y(t)$) la ecuación es ordinaria (EDO); con varias ($u(x,t)$) se usa $\partial$ y la ecuación es en derivadas parciales (EDP). Aquí aparece $\partial$ en $\partial M/\partial y$ (exactas) y en el gradiente $\nabla L$ del entrenamiento.

### 2.3 Del fenómeno a la ecuación: el decaimiento (diapositiva 15)

- Si la tasa de cambio es proporcional a la cantidad, $`y'=-k\ y`$, la solución es una exponencial:

```math
y(t)=y_0\ e^{-kt},\qquad \text{vida media}=\frac{\ln 2}{k}
```

  Con $`y_0=100`$ y $k=0{,}5$: vida media $1{,}386$ y $`y(10)=100\ e^{-5}\approx0{,}674`$.

### 2.4 Clasificación y linealidad (diapositivas 16–17)

| Criterio | Tipos | Ejemplo |
|----------|-------|---------|
| Derivadas | Ordinaria (EDO) o parcial (EDP) | $`y'=-2y`$ es EDO |
| Orden | La mayor derivada que aparece | $`y''+3y'+2y=0`$ es de orden 2 |
| Linealidad | $y$ y sus derivadas a la primera potencia | $`y'=y^2`$ no es lineal |
| Autónoma | No depende de $t$ de forma explícita | $`y'=y(1-y)`$ |
| Homogénea | El término independiente es cero | $`y'+y=0`$ sí; $`y'+y=t`$ no |

- **Lineal** = $y$ e $y'$ solo a la primera potencia y multiplicadas por funciones de $t$. No son lineales: $`y^2`$, $`\mathrm{sen}(y)`$, $`y\cdot y'`$. En una lineal homogénea, la suma de dos soluciones también es solución; por eso hay métodos generales.

### 2.5 Soluciones y la constante $C$ (diapositivas 18–20)

- **General:** una familia de curvas con una constante, p. ej. $`y=C\ e^{-2t}`$ para $`y'=-2y`$. **Particular:** una condición inicial fija $C$ (si $y(0)=3$, entonces $C=3$).
- **Por qué aparece $C$:** derivar y integrar son inversas, pero **derivar pierde información**. $t^2+3$ y $t^2-7$ tienen la misma derivada $2t$, así que al deshacerla no se sabe qué constante había: $`\int 2t\ dt=t^2+C`$ son infinitas curvas, cada una desplazada hacia arriba o abajo. Hay que desconfiar de respuestas sin $C$.
- **Verificar** una solución: derivarla, sustituir en ambos lados de la ecuación y comprobar que son iguales para todo $t$ y todo $C$.
- **Demostrar** es mostrar con evidencia matemática que algo se cumple; se hace con técnicas como la inducción o la negación (contradicción). Encontrar una función que modele un comportamiento es la mitad; la otra mitad es demostrar que lo describe. Se dejan videos de demostración por inducción y por negación.
- Saber qué es una función ayuda a descartar candidatas: un círculo no es función (un mismo $x$ apunta a dos $y$).

### 2.6 Existencia y unicidad; campo de direcciones (diapositivas 21–22)

- **Problema de valor inicial:** $`y'=f(t,y),\ y(t_0)=y_0`$. Si $f$ y $\partial f/\partial y$ son continuas cerca de $`(t_0,y_0)`$, existe una **única** solución local (Picard-Lindelöf). Contraejemplo: $`y'=3y^{2/3}`$ con $y(0)=0$ tiene dos soluciones, $y=0$ y $y=t^3$.
- **Geometría:** el campo de direcciones asigna una pendiente a cada punto $(t,y)$ y las soluciones siguen los segmentos. Una ecuación diferencial se modela algebraica y geométricamente, y el álgebra representa la geometría. Es la misma idea de las redes neuronales: aproximar un comportamiento con segmentos de pendiente conocida. Ejemplo: $`y'=t-y`$ con $y(0)=1$ da $`y=t-1+2e^{-t}`$ y $y(2)=1{,}271$.

---

## 3. Bloque B — Ecuaciones de primer orden (diapositivas 23–42)

### 3.1 La $d$ dentro de una integral (diapositiva 24)

- En $`\int f(t)\ dt`$: $\int$ es una S alargada («suma»), $f(t)$ es la altura de cada tramo y $dt$ su ancho infinitesimal; altura por ancho es un área pequeña y la integral suma infinitas áreas pequeñas. La $dt$ indica **respecto a qué variable** se integra.
- La integral mide el **área bajo la curva**. Antes del cálculo se aproximaba con rectángulos, que dejaban pedazos sin cubrir; la integral lo hace de forma exacta.
- $y'$ y $dy/dt$ son la misma derivada; al separar variables, $dy$ y $dt$ se pasan cada una a su lado y se integra respecto a su propia variable.

### 3.2 Ecuaciones separables (diapositivas 25–27)

```math
\frac{dy}{dt}=g(t)\ h(y)\ \Rightarrow\ \int\frac{dy}{h(y)}=\int g(t)\ dt
```

Ejemplo $`y'=t\ y`$: (1) separar, $`dy/y=t\ dt`$; (2) integrar, $`\ln|y|=t^2/2+c`$; (3) despejar, $`y=C\ e^{t^2/2}`$ (con $`C=\pm e^c`$).

- **Dividir por $y$ pierde soluciones:** $y=0$ también cumple $y'=ty$ y se pierde al dividir; es el caso $C=0$. Es como al despejar: se puede sumar o restar a ambos lados, pero «pasar» términos sin cuidado hace perder información.
- **Valor absoluto:** al quitar $`\ln|y|`$ aparece el signo, así que $`C=\pm e^c`$; no se sabe qué constante había, por eso se escribe $C$.
- **Verificar siempre:** derivar $`y=C\ e^{t^2/2}`$ da $`C\ t\ e^{t^2/2}=t\ y`$.

### 3.3 Ecuaciones lineales: factor integrante (diapositivas 28–31)

```math
y'+p(t)\ y=q(t),\qquad \mu(t)=e^{\int p(t)\ dt},\qquad (\mu\ y)'=\mu\ q\ \Rightarrow\ y=\frac{1}{\mu}\left(\int\mu\ q\ dt+C\right)
```

- **Por qué funciona:** el factor integrante no se adivina, se **exige**: se pide que el lado izquierdo sea la derivada de un producto. Al multiplicar por $\mu$, $`\mu y'+\mu p\ y`$ debe coincidir con $`(\mu y)'=\mu y'+\mu' y`$ (regla del producto); eso obliga a $`\mu'=p\ \mu`$, que es separable y da $`\mu=e^{\int p\ dt}`$. Después se integra y se divide entre $\mu$.
- **$+C$ es esencial:** al integrar se pierde la constante que tenía la expresión.
- **Ejemplo** $`y'+y=t`$, $y(0)=1$: $p=1$, $q=t$, $`\mu=e^t`$; $`(e^t y)'=t\ e^t`$; integrando por partes, $`e^t y=t\ e^t-e^t+C`$, o sea $`y=t-1+C\ e^{-t}`$. Con $y(0)=1$ resulta $C=2$ y $`y=t-1+2e^{-t}`$, con $y(2)=1{,}271$.

### 3.4 Ecuaciones exactas (diapositivas 32–34)

- Una función $\psi(t,y)$ cambia según $`d\psi=\frac{\partial\psi}{\partial t}dt+\frac{\partial\psi}{\partial y}dy`$. La ecuación $`M\ dt+N\ dy=0`$ es **exacta** cuando su lado izquierdo es justo $d\psi$: $M$ es cuánto cambia $\psi$ al mover $t$ con $y$ fija, y $N$ cuánto al mover $y$ con $t$ fija. **Prueba:** las derivadas cruzadas coinciden.

```math
\frac{\partial M}{\partial y}=\frac{\partial N}{\partial t}\ \Rightarrow\ \exists\ \psi:\ \frac{\partial\psi}{\partial t}=M,\ \frac{\partial\psi}{\partial y}=N,\ \ \psi(t,y)=C
```

- Si $d\psi=0$, $\psi$ no cambia a lo largo de una solución: las soluciones son **curvas de nivel** de $\psi$. $M$ y $N$ son los coeficientes de $dt$ y $dy$; la $dt$ no es un coeficiente, es la diferencial.
- **Ejemplo** $`2ty\ dt+t^2\ dy=0`$: $M=2ty$, $`N=t^2`$ y $`\partial M/\partial y=2t=\partial N/\partial t`$, así que es exacta. Se integra $M$ respecto a $t$ **tratando $y$ como constante**: $`\psi=t^2y+g(y)`$, donde $g(y)$ hace de «constante» y puede depender de $y$. Derivar respecto a $y$ da $`t^2+g'(y)`$, que debe coincidir con $`N=t^2`$; entonces $`g'(y)=0`$ y $`\psi=t^2y=C`$, es decir $`y=C/t^2`$.
- Se valida derivando el resultado y comprobando que se recupera la ecuación original.

### 3.5 Ley de enfriamiento de Newton (diapositivas 35–37)

- La rapidez con que cambia la temperatura de un objeto es **proporcional a la diferencia** entre su temperatura y la del medio. Cuanto mayor la diferencia, más rápido cambia, y el ritmo baja a medida que ambas temperaturas se igualan; por eso son derivadas.

```math
T'=-k\ (T-T_{\mathrm{amb}})
```

  $T(t)$: temperatura del objeto en °C; $`T_{\mathrm{amb}}`$: temperatura del ambiente (constante); $k>0$ (en 1/min): qué tan rápido intercambia calor. **El signo menos:** si $`T>T_{\mathrm{amb}}`$, $T'<0$ y se enfría; si $`T<T_{\mathrm{amb}}`$, $T'>0$ y se calienta. Cuando la diferencia se anula, el cambio se detiene.
- **Solución con cambio de variable** $`u=T-T_{\mathrm{amb}}`$: como $`T_{\mathrm{amb}}`$ es constante, $`u'=T'=-k\ u`$, un **decaimiento exponencial** con $`u=u_0e^{-kt}`$. Luego se deshace el cambio.
- **Ejemplo ilustrativo** (café a 90 °C, cuarto a 20 °C, $k=0{,}1$ por minuto): $`u_0=70`$ y

```math
T(t)=20+70\ e^{-0{,}1\ t},\qquad T(10)\approx45{,}8\ ^\circ\mathrm{C},\qquad 40=20+70e^{-0{,}1t}\Rightarrow t=\frac{\ln 3{,}5}{0{,}1}\approx12{,}5\ \text{min}
```

- **Qué se aprende:** modelar la ecuación lleva a **la función** que describe el comportamiento, y de ella se despeja lo que se necesita (aquí, cuánto esperar para que el café llegue a 40 °C). El procedimiento general: plantear la razón de cambio, derivar o integrar según convenga, hasta llegar a una expresión exacta.

### 3.6 Crecimiento logístico (diapositivas 38–40)

```math
P'=r\ P\left(1-\frac{P}{K}\right),\qquad P(t)=\frac{K}{1+A\ e^{-rt}},\quad A=\frac{K-P_0}{P_0}
```

- $P(t)$: población en $t$; $r$: tasa de crecimiento cuando hay espacio de sobra; $K$: capacidad de carga; el factor $(1-P/K)$ es el **freno**: casi 1 si $P$ es pequeña, 0 si $P=K$ y negativo si $P>K$.
- Se resuelve separando variables, con fracciones parciales $`\frac{1}{P(1-P/K)}=\frac{1}{P}+\frac{1}{K-P}`$ e integrando: $`\ln|P/(K-P)|=rt+c`$.
- **Ejemplo ilustrativo** ($K=1000$, $r=0{,}8$, $`P_0=50`$): $A=19$, $P(5)\approx741{,}8$ y punto de inflexión en $`t=\ln19/0{,}8\approx3{,}68`$ (donde el crecimiento es más rápido).
- **Aplicación comentada: predicción de inventario.** Con datos históricos (un año ya permite un buen modelo; dos es ideal) un modelo aprende cómo se mueve cada producto. Hay que entender conceptos como la **merma** y registrar variables externas que mueven el inventario (pedidos fijos de grandes clientes, producción, logística, tiempos de llegada) como eventos vinculantes; el modelo descarta las que no influyen. Se pueden emitir alertas días, semanas o, en manufactura, meses antes de que falte producto.

### 3.7 Equilibrios y estabilidad (diapositiva 41)

- Un **equilibrio** $`y^*`$ cumple $`f(y^*)=0`$ (donde el cambio se anula). Es **estable** si $`f'(y^*)<0`$ e **inestable** si $`f'(y^*)>0`$.
- En el logístico, $`f(P)=rP(1-P/K)`$ y $`f'(P)=r(1-2P/K)`$: en $P=0$, $f'=r>0$ (inestable: una población pequeña crece); en $P=K$, $f'=-r<0$ (estable: la población tiende a $K$).
- Aplica a poblaciones de insectos y a la ecología: los ecosistemas son muy sensibles (una colmena se desestabiliza si se altera su ciclo o su agua) y la ecología busca dónde están sus equilibrios. En sistemas, la estabilidad se lee con **valores propios** (bloque C).

### 3.8 Modelos clásicos de primer orden (diapositiva 42)

| Modelo | Ecuación | Dónde aparece |
|--------|----------|---------------|
| Decaimiento | $`y'=-k\ y`$ | Radiactividad, fármaco en la sangre |
| Enfriamiento | $`T'=-k(T-T_{\mathrm{amb}})`$ | Temperatura de un objeto |
| Logístico | $`P'=rP(1-P/K)`$ | Poblaciones, adopción de un producto |
| Circuito RC | $`RC\ V'+V=V_{\mathrm{in}}`$ | Voltaje de un condensador (por eso la electrónica usa ecuaciones diferenciales) |
| Mezclas | $`y'=\text{entrada}-\text{salida}`$ | Concentración en un tanque |

- **Lo que viene (bloque C):** segundo orden y sistemas. Es la misma matemática de la electrónica, los sistemas eléctricos y la computación que involucra robots: «la capa física de la IA». Se verá con animaciones de oscilaciones y electrónica.

---

## Conceptos clave

- **Ecuación diferencial** = relación entre una función desconocida y sus derivadas; **resolverla** es encontrar la función. Por eso modela comportamientos y sistemas.
- La **derivada** es la razón de cambio; la $d$ es un cambio infinitesimal ($\Delta\to0$). Las cuatro notaciones (Leibniz, Lagrange, Newton, operador) son equivalentes.
- **Derivar pierde información, integrar devuelve una familia**: de ahí la constante $C$; la condición inicial la fija.
- **Separable:** separar, integrar, despejar; cuidado con perder $y=0$ y con el valor absoluto. **Lineal:** factor integrante $`\mu=e^{\int p\ dt}`$, que convierte el lado izquierdo en $`(\mu y)'`$. **Exacta:** $`\partial M/\partial y=\partial N/\partial t`$ y solución $`\psi=C`$.
- **Enfriamiento de Newton** (decaimiento hacia el ambiente, con cambio de variable) y **crecimiento logístico** (freno por capacidad de carga $K$) son los modelos tipo.
- **Equilibrio** $`f(y^*)=0`$: estable si $`f'(y^*)<0`$, inestable si $`f'(y^*)>0`$.
- El valor está en **entender el trasfondo**: la mecánica de resolver se automatiza cada vez más.

---

## Fuera del PDF — logística, tareas y metodología

- **Material de la semana (7 al 13 de diciembre, en el campus):** la presentación completa (todo lo visto, sin excepción), **dos videos, un documento** y una **práctica de cuatro ejercicios pequeños**. Al terminar la sesión faltaba subir el video y los dos documentos; hay que revisar el campus.
- **Práctica anterior:** se pide entregar «la práctica de la semana pasada», que ya está en revisión. La sesión no dice cuál es; hay que confirmarlo en el campus.
- **Examen para la casa:** unos **6 ejercicios** (no 60), con enfoque en razonar y analizar lo visto, no en la mecánica. Se entrega **hasta el viernes** de la semana de la última clase (hay que confirmar la fecha en el campus) y se revisa ese mismo viernes o el sábado. Se incluirán algunos ejercicios de los temas de esta clase.
- **Siguiente clase (la última del curso):** segundo orden y sistemas, con animaciones de electrónica y oscilaciones, y un repaso que conecte lo visto con esos temas.
- **Pendiente de álgebra lineal:** la proyección ortogonal y la mejor aproximación sobre una recta (diapositivas 27 a 29 de la primera presentación: 27–28 teoría, 29 práctica) no se alcanzó a ver; se prepara material aparte para estudiarlo por cuenta propia.
