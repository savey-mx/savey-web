# 934MN · Foro Doctoral «Dra. Eloisa Iris Arreola Cruz»

Paquete **Plata** · sábado 9 de enero de 2027, 9:00 a. m. · Auditorio de la
Universidad Anáhuac, Nicolás Romero

```
i/934mn/
  index.html        la invitación
  lista/index.html  el panel de confirmaciones
  musica/           aquí va la pista (todavía vacía)
  arte/             el escudo, recortado de su propio arte
```

## Las dos ligas

| | Liga |
|---|---|
| Invitación | `saveystudio.com/i/934mn/` |
| Panel | `saveystudio.com/i/934mn/lista/` |

Una sola liga para los 49 invitados. Plata no lleva pases.

El `.exec` de confirmaciones **ya está puesto** en los dos archivos: es el
mismo Apps Script multi-evento de las otras. `934mn` aparece solo en la hoja
con la primera respuesta.

## Importante: revisa tu hoja

El WhatsApp de Iris llegó como `#ERROR!`, igual que el de Ana en el
Blessingway. **Dos de dos no es casualidad.**

Lo más probable es que sea Google Sheets interpretando el número como
fórmula: si el cliente escribe `+52 55 ...`, el `+` al principio hace que la
celda intente calcular algo y devuelva `#ERROR!`. Si es eso, estás perdiendo
el teléfono de **todos** los clientes, que es justo por donde cobras.

Dos arreglos posibles, cualquiera sirve:

- En el Apps Script, escribe el valor con un apóstrofo al principio
  (`"'" + d.whatsapp`), que obliga a Sheets a tratarlo como texto.
- O dale formato de texto plano a toda esa columna antes de que lleguen
  más respuestas.

Vale la pena que lo revises antes del siguiente cuestionario.

## Lo que falta

### 1. La música

Iris pidió *We Are the Champions*. El reproductor ya está armado: pon el
archivo en `musica/foro.mp3`, con ese nombre exacto, y el botón aparece solo.
Mientras no esté, **no sale un botón roto: simplemente no hay botón.**

La música arranca al tocar «Abrir la invitación», que es el único gesto que
deja a los navegadores reproducir audio. El botón de abajo queda para
silenciar y volver a poner.

Lo de siempre con las canciones comerciales: la grabación es de Queen. Para
una página privada de 49 invitados el riesgo es mínimo, pero ahí está la
opción de un instrumental con licencia si prefieres curarte en salud.

### 2. El álbum compartido · un paso en Cloudflare

Ya di de alta `934mn` en `album/index.html`, con el marino y el dorado. Falta
**agregarlo a la variable `EVENTOS` del Worker**, o las fotos no van a subir.

En `dash.cloudflare.com` → *Workers & Pages* → **savey-album** → *Settings* →
*Variables and Secrets*. Edita `EVENTOS` y agrega `,934mn` al final. Te va a
quedar algo así:

```
regina-5,tamara-xv,226zf,934mn
```

*Save and deploy*, y pruébalo abriendo `saveystudio.com/album/?e=934mn` desde
el teléfono. Si sube una foto, quedó.

**Ojo con el paquete.** El álbum compartido es de **Oro**; Iris contrató
**Plata**. Lo dejé armado porque me lo pediste, pero decide si va como cortesía
o si le cobras la diferencia, para que tu lista de paquetes siga siendo cierta.

### 3. El WhatsApp de Iris

Para mandarle la liga y para ponerlo como respaldo en la invitación. Ahorita
tiene el de Savey:

```js
wa:'5215618906790',   /* cámbialo por el de Iris */
```

### 4. ~~La fecha límite~~ · ya quedó

**31 de diciembre**, como pediste. Aparece bajo el formulario de confirmación.
Se cambia en `fechaLimite` de `index.html`.

### 5. ~~El escudo~~ · ya quedó

Iris mandó el arte con el escudo y ya está puesto, en la portada y en la
pantalla de apertura. Lo recorté con transparencia a partir de ese archivo:
como el fondo y los huecos del escudo son muy oscuros y su tinta es clara,
saqué el canal alfa por luminancia. Va sobre marino, así que se ve igual que
en el original. Está en `arte/anahuac.webp`.

## Decisiones que tomé

**El programa va completo, con los once puntos.** Solo le corregí acentos
(«Musica», «Dirigira», «Jose Sanchez» venían sin ellos) y le acomodé la
redacción para que se lea parejo. Los nombres y las horas están tal cual,
incluido «Dr. Mauricio Rawath Rubio», que no toqué.

**El punto de las 11:30 lo completé con la imagen.** El texto que me pasaste se
cortaba en «Música y convivencia»; en el cartel seguía la línea de que la
Mtra. Mercedes Contreras Arroyo dirige unas palabras. Por eso aparece.

**Agregué una sección de doctorantes** con los dos proyectos de tesis, que es
lo que pediste. Los títulos están transcritos tal cual de los carteles, y va
primero Rosalinda, igual que en la galería y que en el programa, donde ella
tiene la 1.ª participación.

**El nombre de la Dra. Iris sale solo en la portada de adentro**, debajo de
«Foro Doctoral». En la pantalla de apertura, la del botón, no aparece: ahí van
el escudo, «Invitación académica», el título, el doctorado y la fecha.

**El escudo ya trae el nombre del Centro Universitario**, por eso en la
portada no se repite en texto. En su lugar va «Invitación académica», que es
la frase que ellos mismos usan en su arte.

**La pantalla de apertura no lleva foto del campus, y fue a propósito.**
Buscando en internet, todo lo que sale es la **Universidad Anáhuac**, la red
nacional de universidades privadas, que es otra institución distinta al
**Colegio Anáhuac · Centro Universitario y de Estudios Profesionales N.R.** de
Nicolás Romero. No tengo manera de saber cuál edificio es el suyo, y poner el
de otra escuela en su propia invitación sería peor que no poner ninguno.

En su lugar le di producción con material suyo: un degradado radial que aclara
el centro donde va el escudo, un marco de hilo dorado como el de una invitación
impresa, y una **rama de laurel**, el mismo motivo que rodea su escudo, arriba
a la derecha y girada abajo a la izquierda para que la composición cierre en
diagonal.

El laurel va **dibujado en vector**, no recortado de la imagen. El primer
intento sí lo recorté del arte, pero esa zona del JPEG casi no tenía contraste
y al forzarlo salieron los bloques de compresión. Trazado se ve nítido a
cualquier tamaño, pesa 2.9 KB en vez de 21 KB y el color entra por CSS, así que
se cambia en una línea.

Si Iris te manda una foto del plantel, se la pongo de fondo en dos minutos:
el degradado ya está armado para recibirla.

**Marqué tres momentos del programa con rombo dorado sólido:** el inicio del
foro, la toma de protesta y el brindis. Son los que cambian de tono.

**La sección de padrinos dice «Las madrinas»,** porque las dos lo son. Les puse
su papel debajo —madrina de la generación y madrina del Dr. José Sánchez— que
lo saqué del programa.

## El diseño

Marino, dorado y blanco, como pediste, tomados de sus carteles. Tipografía
Playfair Display, que es la que se usa en diplomas y programas de ceremonia.
El adorno que se repite es una **regla doble con un rombo al centro**, el
recurso clásico de un programa impreso formal.

Las secciones alternan fondo marino y fondo claro para que el recorrido tenga
ritmo: portada, cuenta regresiva, madrinas y cierre van en marino.

La pantalla de apertura va encima de la carga del motor, así que la invitación
termina de bajar por detrás y al tocar ya está todo listo.

**La transición es de telón.** El fondo de esa pantalla son dos mitades que se
abren hacia los lados, como un portafolio. Primero sale el contenido —escudo,
texto y marco se desvanecen en 0.4 s— y recién entonces arrancan los telones,
para que se abran ya vacíos. El degradado está puesto a 100vw en las dos
mitades y se traslapan 3 px, así que la costura del centro no se ve. Dura
1.35 s en total.

## Lo que Plata no incluye

Por si Iris pregunta: pases personalizados, álbum compartido y save the date
son de Oro. Las cuatro secciones que pidió —cuenta regresiva, padrinos, código
de vestimenta y actividades del evento— están las cuatro.
