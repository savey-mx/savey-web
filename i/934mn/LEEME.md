# 934MN · Foro Doctoral «Dra. Eloisa Iris Arreola Cruz»

Paquete **Plata** · sábado 9 de enero de 2027, 9:00 a. m. · Auditorio de la
Universidad Anáhuac, Nicolás Romero

```
i/934mn/
  index.html        la invitación
  lista/index.html  el panel de confirmaciones
  musica/           aquí va la pista (todavía vacía)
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

### 4. La fecha límite para confirmar

No venía en el cuestionario. Puse **2 de enero**, una semana antes. Se cambia
en `fechaLimite` de `index.html`.

### 5. El escudo de la Anáhuac, si lo quieren

No lo puse. Lo único que tengo son los carteles en JPEG, con fondo azul, y
recortarlo de ahí se vería sucio. Si Iris te pasa el logo en PNG con fondo
transparente, lo coloco en la portada.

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

## Lo que Plata no incluye

Por si Iris pregunta: pases personalizados, álbum compartido y save the date
son de Oro. Las cuatro secciones que pidió —cuenta regresiva, padrinos, código
de vestimenta y actividades del evento— están las cuatro.
