# Estudia con nosotros · tarjeta de cita

## Revisión humana 2026-12-01

La usuaria solicita adaptar únicamente la tarjeta de cita con asesor tomando la referencia visual adjunta: fondo naranja exacto #ff5900, imagen de Leonel, título «Cita con un asesor», subtítulo gris «Presencial o Virtual». Conservar literalmente el párrafo y el botón (contenido, destino y estilo); no añadir WhatsApp, correo ni otras acciones. Mantener las dimensiones existentes. Ajuste local, pendiente de aprobación para publicar.

Se utiliza el token existente `--color-brand-primary` → `--orange` (#ff5900), y el recurso existente `assets/oferta-academica/formulario/leonel-formulario-1.png`. Fotografía/ilustración encuadrada en la cabecera con fondo claro y esquinas del sistema; no se altera el archivo de imagen.

Se mantiene la composición 60/40 y el tamaño de la tarjeta mediante reserva de la altura del encabezado anterior; título y subtítulo ocupan ese espacio. Estilos exclusivos de `.ecn-page`. Componentes compartidos sin cambios.

Validación: dimensiones idénticas antes/después en1440,1024,861,768,390 y320px; párrafo y botón idénticos; sin desbordamiento horizontal. No se toman capturas.

### Leonel con brazos cruzados

### Revisión de contraste y fondo transparente · 2026-12-01

Usuaria autoriza probar Leonel sin fondo manteniendo tarjeta naranja, título negro, textos oscuros y botón blanco con letras moradas. Variante `assets/leonel-asesor-transparente.png` generada con la herramienta integrada, fondo alfa y manos naranjas; se preservan variantes previas. Prompt: retirar exclusivamente fondo lila; conservar ilustración, identidad, pose, manos naranjas, camiseta y emblema; cabeza/brazos/codos completos y margen transparente, sin redibujar ni añadir contorno o sombra. PNG1108x1419 RGBA.

Foto con contain y fondo transparente. Texto oscuro mezcla85% color-text con surface; título color-text, botón surface/surface-accent y estado hover/foco del sistema. Dimensiones exactas, párrafo y destino del botón conservados en320,390,768,861,1024 y1440px; sin desbordamiento. Sin capturas ni publicación. Si el naranja del personaje pierde presencia, alternativa sugerida: halo marfil suave únicamente detrás del retrato, sin cambiar el naranja de la tarjeta.

2026-12-01: usuaria solicita la pose de la persona de referencia (brazos cruzados), manteniendo el encuadre móvil. Se genera una variante de Leonel con la herramienta integrada de imágenes, usando la ilustración existente como referencia de identidad. Activo guardado en `assets/leonel-asesor-brazos-cruzados.png`; no se reemplaza el original. Imagen horizontal con fondo lila y cabeza, hombros y brazos completos. `object-fit: contain` evita recortes en todos los tamaños, sin cambiar dimensiones ni textos/botón de tarjeta.

Prompt utilizado: conservar rostro, melena naranja/marrón, ojos, hocico, líneas negras y camiseta blanca/negra con emblema A de Leonel; cambiar solo la pose a ambos brazos cruzados ante el pecho, mirada al visitante y expresión amigable. Retrato ilustrado horizontal3:2 sobre fondo lila claro, desde la parte superior de la melena hasta debajo de los brazos, sin recortar cabeza/manos/codos. Sin nuevos textos, iconos, marcas de agua ni maqueta de interfaz. Herramienta integrada, sin API externa/CLI.

2026-12-01: revisión de usuaria: manos y dedos de Leonel en naranja, igual que sus brazos. Variante corregida mediante herramienta integrada en assets/leonel-asesor-brazos-cruzados-naranja.png, sin cambiar pose, encuadre ni dimensiones. Prompt: cambiar únicamente manos/dedos beige a naranja del pelaje; conservar hocico beige, rostro, camiseta, brazos cruzados, fondo y composición. Ajuste local.

2026-12-01: usuaria solicita prueba local de halo marfil suave detrás de Leonel, manteniendo naranja y dimensiones. Gradiente radial con tokens existentes aplicado detrás del PNG transparente, sin modificar imagen ni tipografía. Nueva propuesta de jerarquía tipográfica pendiente de elección. Sin capturas ni publicación.

2026-12-01: usuaria aprueba jerarquía local: modalidad en etiqueta marfil con texto morado, título negro y párrafo gris carbón. Botón blanco/morado y medidas conservados. Halo permanece como prueba, pendiente de decisión de usuaria. Sin capturas ni publicación.

2026-12-01: usuaria solicita retirar halo detrás de Leonel; fondo de imagen transparente, etiqueta marfil, botón y dimensiones intactos. Sin cambios al naranja #ff5900 de la tarjeta. Ajuste local, sin capturas ni publicación.

2026-12-01: usuaria solicita probar fondo marfil plano únicamente detrás de Leonel, con esquinas redondeadas. Se aplica la misma mezcla marfil de la etiqueta al recuadro de imagen; naranja, etiqueta, botón y dimensiones conservados. Sin capturas ni publicación.

2026-12-01: usuaria solicita alinear títulos y comienzo de párrafos de Tour/Cita manteniendo dimensiones y botones, sin cambiar colores. En escritorio se ubica la etiqueta de modalidad encima del título y se ajusta el espacio del párrafo compensando su altura. Ambos títulos, párrafos y botones alineados; medidas anteriores intactas en seis anchos; composición móvil conservada. Sin capturas ni publicación.

2026-12-01: corrección de usuaria: alinear únicamente títulos. Modalidad regresa debajo del título y párrafo debajo de modalidad, sin compensación para emparejar párrafos. Colores, botones y dimensiones intactos. Reemplaza la alineación previa de párrafos. Solo local, sin capturas.

2026-12-01: usuaria aprueba combinación local: Tour conserva fondo blanco y usa botón naranja con texto negro; Cita vuelve a lila suave (mezcla35% surface-accent-light y surface), botón transparente con texto/borde morado. Leonel, recuadro y etiqueta marfil, títulos alineados, textos, destinos y dimensiones conservados. Estados hover/foco coherentes, sin cambios globales. Sin capturas ni publicación. Sustituye el fondo naranja de la tarjeta y el botón blanco de cita de las pruebas anteriores.

2026-12-01: usuaria solicita letras blancas en botón naranja del Tour, incluidos hover y foco. Solo local; demás colores, tamaños y alineación conservados.

2026-12-01: usuaria aprueba commit, merge y push. Versión final: Tour blanco con botón naranja/texto blanco; Cita lila suave, título negro, modalidad marfil/morado, párrafo carbón y botón transparente con borde morado; Leonel con brazos cruzados y manos naranjas, PNG transparente sobre recuadro marfil sin halo. Solo títulos alineados; tamaños y destinos conservados. Las pruebas intermedias de fondo naranja, halo y retratos previos quedan superadas.
