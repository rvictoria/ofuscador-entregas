# Zenchai · guía para probarlo

Zenchai protege los datos de tus clientes antes de que lleguen a una IA: ChatGPT, Claude,
Gemini, Copilot, Perplexity, DeepSeek, Grok, Mistral y el Modo IA de Google en el navegador, cualquier otro programa con un atajo y, si
programas, Claude Code, Codex y GitHub Copilot (en la terminal y en VS Code). Cambia cada nombre, DNI, IBAN, dirección… por una etiqueta como
`[PERSONA_1]`. Guarda en tu equipo, cifrado, qué hay detrás de cada etiqueta, y vuelve a poner los
datos reales cuando lees la respuesta. No hay servidor: nada sale de tu equipo salvo el texto ya
protegido que tú envías a la IA.

Es una versión de prueba. **Revisa siempre la lista de datos antes de enviar.** Sigues siendo
responsable de los datos de tus clientes.

## Lo que necesitas

| | |
|---|---|
| Sistema | Windows 10 u 11 de 64 bits. No hace falta ser administrador. |
| Navegador | Google Chrome o Microsoft Edge. |
| Memoria | 8 GB de RAM o más. Zenchai usa unos 400 MB mientras está abierto, y hasta unos 600 MB más mientras lee un documento largo. |
| Procesador | Cualquiera de los últimos años. Los mensajes se revisan en menos de un segundo; un documento de unas 60 páginas tarda unos 20 segundos con 8 núcleos y unos 30 con 4 o menos. |
| Disco | Unos 300 MB instalado, más los 256 MB del instalador, que puedes borrar después. |
| Otros | WebView2, que ya viene con Windows 11 y con casi todos los Windows 10. Si falta, el instalador lo descarga: instala con conexión a internet. |

## 1. Instalar (5 minutos)

1. En la pestaña **Releases**, abre la última versión y descarga `Zenchai_<versión>_x64-setup.exe`.
2. Ábrelo. Windows avisará de «editor desconocido», porque el instalador aún no lleva certificado:
   pulsa **Más información → Ejecutar de todas formas**. No pide permisos de administrador.
3. Se abre el **asistente de bienvenida**. Síguelo: te pide el **código de invitación** que te hemos
   mandado por correo y te muestra la **licencia de uso** del piloto, que puedes guardar y que tienes
   que aceptar para seguir. Después te ayuda a crear tu catálogo (**apunta la contraseña: no se puede
   recuperar**), te pregunta dónde usas la IA y, según lo que marques, te guía para poner la
   extensión en Chrome o en Edge, probar el atajo de «Proteger texto», añadir tus primeros clientes y activar
   los códigos que uses en tu trabajo (de Jira, facturas, usuarios de Windows o de redes…).

El programa se queda en el icono junto al reloj, arranca al iniciar sesión y avisa cuando hay una
versión nueva. El asistente se puede repetir en **Ajustes → General**.

## 2. La extensión se actualiza con el programa

La extensión viene dentro de Zenchai, en la carpeta `extension` de su instalación (el asistente te da la
ruta para copiarla). Cárgala desde ahí una sola vez: en Chrome, con «Cargar descomprimida» en
`chrome://extensions`; en Edge, con «Cargar desempaquetada» en `edge://extensions`. En los dos hay que
activar antes el «Modo de desarrollador». Si usas los dos navegadores, cárgala en los dos.
Cuando el programa se actualiza, la carpeta cambia con él y la extensión se recarga sola la próxima vez
que abres Chrome o la usas: no tienes que descargar nada ni pulsar ↻.

Si la cargaste desde otra carpeta (por ejemplo, de un `.zip` anterior), la extensión te lo dirá en su
ventana: quítala y vuelve a cargarla desde la carpeta `extension` de Zenchai.

Si Chrome no deja entrar a la extensión en algún sitio (en sus **Detalles → Acceso a sitios**, «Al hacer
clic»), la extensión te lo dice: en un chat, su ventana pone «Zenchai no está funcionando en esta página»;
en Claude, al abrir un documento (artefacto), sale un aviso porque sin ese permiso no aparece el botón «Ver
con mis datos». En los dos casos, pulsa el icono de Zenchai y **«Permitir»**, acepta lo que pregunta Chrome
y recarga la página.

**Dónde protege la extensión:** ChatGPT, claude.ai, Gemini, Copilot (copilot.com,
copilot.microsoft.com y el de Microsoft 365), Perplexity, DeepSeek, Grok, Mistral y el Modo IA de Google. Al Modo IA entra por
**google.com/ai** o con el botón «Modo IA» de la portada de Google, que te lleva ahí. **No escribas
datos en el cuadro de búsqueda normal de Google:** le manda a Google lo que escribes mientras lo
escribes, antes de que nada pueda protegerlo. Si ya habías escrito algo al pulsar «Modo IA», el
Zenchai lo para y te avisa. Las imágenes y los ficheros que adjuntes con el «+» de ese cuadro sí
se protegen.

**¿Prefieres una ventana propia, como una aplicación?** Abre claude.ai en el Chrome donde tienes la
extensión e instálalo: **⋮ › Enviar, guardar y compartir › Instalar página como aplicación**. Se abre en su
ventana, con la extensión puesta. No es lo mismo que la aplicación de Claude para Windows: en esa, Zenchai
solo protege la pestaña Code.

## 3. Prueba de 5 minutos

Usa datos inventados la primera vez.

1. **En ChatGPT, Claude, Gemini, Copilot, Perplexity, DeepSeek, Grok, Mistral o el Modo IA de Google**, escribe algo como «Redacta un correo a Laura Méndez Ortega, con DNI
   48291735S, para recordarle el pago a la cuenta ES91 2100 0418 4502 0005 1332» y pulsa Enviar.
   Zenchai te enseña los datos que va a ocultar. Acepta y mira cómo llega el mensaje a la IA,
   con etiquetas, y cómo ves tú la respuesta, con los datos reales. En Claude, pídele que lo ponga
   «en un artefacto»: el documento sale aparte, con etiquetas, y arriba a la derecha tiene el botón
   **«Ver con mis datos»**, que lo abre con tus datos para copiarlo a Word. Lo que descargues de
   Claude sale con etiquetas: ábrelo con «Restaurar un fichero» en el botón de la extensión.
2. **Adjunta un documento** (Word, Excel, PowerPoint o PDF, también escaneado), eligiéndolo,
   arrastrándolo o pegándolo. Pulsa «Adjuntar protegido»: se adjunta una copia con los datos
   cambiados.
3. **En cualquier otro programa** (Word, Outlook, el navegador…), copia un texto con Ctrl+C y
   pulsa **Ctrl+Alt+O**. Se abre «Proteger texto» con ese texto ya revisado: copia la versión
   protegida y pégala en la IA. Cuando copies su respuesta, vuelve con el mismo atajo y se pega
   en tu programa con los datos reales. A la derecha ves qué se oculta y los avisos; lo menos
   habitual está en «Más». Cada documento, correo o chat tiene su conversación: la próxima vez que
   pulses el atajo desde él, vuelve a la misma, y la ventana te dice en cuál estás. Cada
   conversación se puede renombrar u olvidar desde su «⋯». En los chats donde está la extensión no
   hace falta este paso: escribe directamente en ellos, que ahí protege la extensión.
4. **El catálogo**: en el panel, **Mis datos**, añade los nombres de tus clientes que quieras ocultar siempre.
   Si ya los tienes en un Excel o un CSV, pulsa **«Importar nombres…»**: elige la hoja, marca los que
   quieras y se añaden de una vez.
   Si usas códigos propios (un número de empleado como «A00000Z»), selecciona uno en la revisión,
   marca **«Y todo lo que tenga la misma forma»** y di qué es: desde entonces se ocultan todos los
   que tengan esa forma. Vale también para códigos con una marca en mayúsculas al principio o al
   final: de «XX_Halcón» se aprende todo lo que empieza por «XX_». Se ven y se borran en el panel,
   Mis datos, **«Formas aprendidas»**. Al seleccionar algo en la revisión también puedes pulsar
   **«Escribir una expresión regular…»**: te dice qué encuentra en el mensaje mientras la escribes. En el
   panel puedes escribir una expresión regular (o afinar
   la de una forma aprendida con **«Editar como expresión»**), probarla con un texto tuyo antes de
   guardarla, y activar **plantillas** ya hechas: códigos de Jira, incidencias, facturas, usuarios
   de Windows o de redes sociales. En la ficha de cada forma, **«Categoría»** la pone en una de las
   tarjetas de Inicio (como «Personas») o en una categoría tuya («Datos internos», con **«Nueva
   categoría…»**), que sale en Inicio como una tarjeta más para decidir si se oculta, avisa o queda
   sin proteger, y cuenta aparte en el informe de protección.
5. **Pistas que señalan a alguien sin decir su nombre.** En cualquiera de esos chats, escribe «Mi clienta
   tiene 47 años, vive en Albarracín y dirige la ferretería del pueblo. ¿Qué IVA aplica a sus
   ventas?». No hay nombre, pero la revisión avisa: **«Puede señalar a una persona»**, y propone
   decirlo con menos detalle («un pueblo de Teruel», «la tienda del pueblo…»), con el número de
   personas a las que encajaría. Pulsa **Generalizar** y mira el mensaje antes de enviarlo: cambia solo
   donde se leyó esa pista (no otra mención del mismo nombre, como un juzgado), y debajo sale «Generalizado: … deshacer» por
   si prefieres volver atrás. También puedes enviarlo tal cual: tú decides.
6. **Lo que la IA sabe.** En el panel, **Historial** → **Conversaciones** → abre esa conversación → pestaña
   **«Lo que la IA sabe»**: lo que la IA conoce de esa persona sumando todos los mensajes, con el
   detalle con que salió cada dato y a cuántas personas encaja. Prueba a contar las pistas en
   mensajes separados («Vive en Albarracín.», luego «Tiene 47 años.»): se suman igual.
7. **Para qué usas la IA.** En el panel, **Ajustes** → **Protección** → «Para qué usas la IA», elige tu caso
   (asuntos legales, salud, personas de tu trabajo). Cambia qué detalle se conserva: con «Salud»,
   por ejemplo, la edad exacta no se toca.

8. **Fotos y caras.** Adjunta una foto o una captura con alguien (PNG, JPEG, WebP, GIF, TIFF, BMP
   AVIF o una foto HEIC del iPhone), aunque no lleve nada escrito. Antes de adjuntarla te enseña la
   copia con las caras y los datos escritos bajo recuadros negros, y eliges «Adjuntar» o «No
   adjuntar»; la original no llega al chat. Una foto HEIC o una imagen AVIF llega como JPEG. Lo mismo pasa con las fotos dentro de un Word,
   un PowerPoint o un PDF, y en las de un Word, un Excel o un PowerPoint también se tapan los datos escritos
   (un pantallazo con un DNI, por ejemplo). En fotos de grupo, mira la copia antes de enviarla: alguna cara pequeña o
   de perfil puede escaparse.

9. **Lo que ya compartiste.** Pide en claude.ai tu exportación (Ajustes › Privacidad › Exportar
   datos). Llega por correo un fichero «manifest…json» con un enlace por cada ZIP: ábrelos en el
   navegador donde tienes Claude, el mismo día (caducan a las 24 horas). En el panel, **Historial** →
   **Lo ya compartido**, elige juntos los ZIP descargados (todos menos frames). En unos minutos verás qué datos de tus
   clientes aparecen en tus conversaciones anteriores a Zenchai, de quién es cada uno y dónde.
   Desde ahí puedes añadirlos a Mis datos. Al terminar, borra los ZIP de Descargas.

Sin revisión, el pueblo donde vive alguien y su fecha de nacimiento salen siempre con menos detalle
(«un pueblo de Teruel», «hacia 1980»), y un aviso te dice qué se ha cambiado. Si se oculta un
nombre que no debía, pulsa **Ver → No ocultar este** en ese aviso.

Si algo te molesta, en el icono del reloj puedes **pausar** la protección 15 minutos, 1 hora o
hasta que la reanudes.

## 4. Cuéntanos qué tal

Lo que más nos ayuda:

- Datos que **no** se ocultaron y deberían (di solo el tipo: «un NIF de empresa», «una matrícula»).
- Cosas que se ocultaron sin motivo.
- Avisos de «Puede señalar a…» que te parecieron exagerados, o propuestas que dejaban el mensaje
  inservible para tu pregunta.
- Si escribes sobre **varias personas a la vez** (tu familia, una plantilla, los herederos de un caso):
  avisos de una persona que en realidad no se reconocía, o personas que sí se reconocían y no
  avisó (di solo el tipo de pista, no los datos).
- Momentos en que preferiste enviar sin proteger o dejaste de usarlo, y por qué.
- Si lo echarías de menos si desapareciera, y cuánto pagarías al mes por él.

**Si algo falla**, en el panel, **Ajustes** → **General** → **Diagnóstico** → **Descargar diagnóstico**, y mándanos el fichero. Lleva
la versión, el estado y los últimos errores, sin textos, nombres ni datos de clientes. Es texto: puedes abrirlo antes de mandarlo.

Para lo demás, **Historial** → **Actividad** muestra solo recuentos, tipos y decisiones (nunca textos ni datos): una captura de esa
pantalla nos sirve. **No nos envíes textos con datos reales de clientes.**

## Desinstalar

Configuración de Windows → Aplicaciones → Zenchai, y quita la extensión en
`chrome://extensions` (o `edge://extensions`). Tus datos cifrados se quedan en `%APPDATA%\Zenchai`: bórrala a mano si
quieres eliminarlos también (si lo instalaste antes de la 0.3.70, borra también el acceso `%APPDATA%\Ofuscador`, que
apunta a ella).
