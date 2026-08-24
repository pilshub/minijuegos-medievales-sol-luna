# Minijuegos Medievales

Pack de tres minijuegos breves con estética de códice medieval: estrategia,
oficio y aventura. Está pensado para sesiones de 3–6 minutos, móvil primero
(390 × 844) y escritorio con teclado.

## Stack y límites

- HTML semántico, CSS vanilla y Canvas 2D para el arte vectorial de cada juego.
- JavaScript inline, sin framework, build, dependencias, red, fuentes remotas ni imágenes externas.
- `devicePixelRatio` para Canvas nítido, `requestAnimationFrame` con delta acotado y pausa al cambiar de pestaña.
- Controles táctiles con mínimo 48 px, `focus-visible` claro, `touch-action: none` en Canvas y respeto a `prefers-reduced-motion`.

## Estructura

- `index.html` — menú heráldico y tres portadas CSS enlazadas.
- `style.css` — paleta de pergamino, tinta, lacre, oro, bosque y pizarra; layout responsive y componentes compartidos.
- `castillo.html` — *Tras las Almenas*.
- `fragua.html` — *La Fragua del Herrero*.
- `heraldo.html` — *El Mensajero del Rey*.
- `.impeccable.md` — contexto y dirección visual persistente.

## Mecánicas y controles

### Tras las Almenas (`castillo.html`)

Defiende la muralla durante cinco oleadas. La partida comienza con 100 de
muralla, 42 monedas, 18 de madera, 20 de piedra, 2 guardias y 1 arquero.
Durante la planificación se puede:

- `#bt-asignar` — contratar el tipo elegido: guardia (6 monedas) o arquero (10 monedas + 2 madera).
- `#bt-reparar` — gastar 2 madera + 2 piedra para recuperar 8% de muralla.
- `#bt-flechas` — preparar una descarga (8 monedas + 3 madera) o dispararla durante el combate; tiene enfriamiento.
- `#bt-oleada` — iniciar la siguiente oleada.

Los arqueros disparan automáticamente y los guardias protegen la puerta.
Infantería, arietes y torres tienen velocidad, vida y daño distintos; las
oleadas 3 y 5 son picos de composición. La madera aumenta durante el combate,
las bajas entregan monedas y cada cierre da recompensa más un pequeño bonus de
reserva. Se gana al superar la oleada 5 y se pierde al llegar la muralla a 0.

Teclado: `A` asignar, `R` reparar, `F` flechas, `Enter`/`O` oleada y `Esc`
pausar o reanudar.

### La Fragua del Herrero (`fragua.html`)

Forja una espada en cuatro ciclos, cada uno con FORJA → TEMPLADO → PULIDO.
En FORJA, `#bt-martillo` golpea la barra de temperatura: la zona dorada da
forma y calidad, un golpe cercano aporta menos y un golpe malo desgasta y crea
grietas. Cuando la forma mínima está lista, `#bt-templar` pasa al TEMPLADO.

En TEMPLADO, `#bt-agua` sumerge la hoja en la ventana azul descendente. En
PULIDO, `#bt-martillo` actúa como `Lima ◀` y `#bt-templar` como `Lima ▶` para
reproducir un patrón de 3, 4, 4 y 5 pasadas. `#bt-entregar` siempre responde
con feedback; solo fija la evaluación después del cuarto ciclo.

Teclado: `Espacio` martillo/lima izquierda, `T` templar/lima derecha, `A`
agua y `Enter` entregar. La puntuación final combina precisión de forja,
temples excelentes y pulido, con penalización por fallos. Rangos: S (90–100),
A (78–89), B (65–77), C (50–64), D (35–49), E (0–34).

### El Mensajero del Rey (`heraldo.html`)

La CABALGATA recorre un camino finito de aproximadamente 65–75 segundos a
ritmo normal. Hay tres carriles, velocidad ascendente suave y obstáculos
telegráficos: rocas, acequias, dos ríos y atajos seguros o arriesgados.
`#bt-izq` y `#bt-der` cambian de carril; `#bt-saltar` inicia un arco de salto.
Cada colisión resta uno de los tres sellos del pergamino y concede una breve
invulnerabilidad. `#bt-interact` muestra «Nada que abrir en el camino» durante
esta fase.

En el BOSQUE el scroll se detiene. Se revela una secuencia de cuatro símbolos
Púa/Puñal y después se oculta. `#bt-izq` introduce Púa, `#bt-der` introduce
Puñal y `#bt-interact` valida. `#bt-saltar` repite la pista con coste de un
esfuerzo visible. Los errores permiten reintentar, pero reducen esfuerzos.
Una secuencia correcta entrega el mensaje y clasifica el resultado como
BUENA, MEDIA o MÍNIMA.

Teclado: `←`/`→` carril o símbolo, `Espacio`/`↑` saltar y `E`/`Enter`
interactuar o validar.

## Persistencia

Cada juego usa una clave independiente de `localStorage` y tolera JSON corrupto
o almacenamiento bloqueado:

- `medieval.castillo.record` — mejor oleada, bajas, muralla y puntuación.
- `medieval.fragua.record` — mejor puntuación y rango.
- `medieval.heraldo.record` — mejor puntuación, puntos, rango y tiempo.

No se envían datos a una red y no hay cuentas.

## Servir localmente

Desde la raíz del repositorio:

```bash
python -m http.server 8000
```

Abre `http://localhost:8000/`. Para detener el servidor local, pulsa `Ctrl+C`.

## Ejecutar Gauntlet

Con Python y el entorno local del proyecto disponibles, ejecuta desde esta
carpeta:

```bash
python C:/Users/fermi/_active/gaming/gauntlet/gauntlet.py run --project .
```

El verificador usa `project_config.json` para comprobar `syntax`, `http`,
`browser` y `play`, incluyendo los selectores de inicio y acciones configurados.
El comando gestiona su servidor temporal; no debe dejarse ningún servidor
activo después de la comprobación.
