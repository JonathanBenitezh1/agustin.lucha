# Formulario de inscripcion a seminarios

Como funciona y como se instala la parte que no esta en el sitio.

> Esta carpeta se llama `_docs` a proposito: GitHub Pages usa Jekyll, y Jekyll no publica
> las carpetas que empiezan con guion bajo. O sea que esto queda versionado en el repo pero
> no se sirve en `agustindestribats.com`. Si alguna vez se agrega un archivo `.nojekyll` a
> la raiz, esta carpeta pasaria a ser publica.

## El recorrido de una inscripcion

```
formulario en la pagina  ->  POST  ->  Apps Script  ->  fila en la planilla
                                                    ->  mail de aviso a Agustin
                                                    ->  mail de confirmacion al inscripto
```

El sitio sigue siendo estatico: no hay servidor ni base de datos. La parte que recibe y
guarda es un script de Google publicado como aplicacion web, y es gratis sin limite de
inscripciones.

## Lo que ya esta hecho en el repo

| Donde | Que |
|---|---|
| `index.html` (seccion `#seminarios`) | La barra desplegable y el formulario, con los campos y la validacion del navegador |
| `index.html` (script al final) | La apertura de la barra, el envio sin recargar la pagina y los mensajes de resultado |
| `style.css` (bloque SEMINARIOS) | Los estilos, con la misma estetica del resto del sitio |
| `_docs/formulario-seminarios.gs` | El codigo que va en Google. Es una copia: el que corre es el del editor de Apps Script |

## Cerrar y reabrir las inscripciones

En `index.html`, la seccion de seminarios tiene un interruptor:

```html
<section id="seminarios" ... data-inscripciones="cerradas">
```

- `cerradas`: no se ven fechas ni formulario. Sale "No hay seminarios abiertos por ahora"
  con un boton de WhatsApp.
- `abiertas`: se ve todo como en diciembre de 2026.

Quedo en `cerradas` despues del seminario del 19 y 20 de diciembre de 2026.

**Para el proximo seminario, en este orden:**

1. En la planilla, cambiarle el nombre a la hoja `Inscripciones` por
   `Inscripciones dic 2026`. Es importante: si las filas viejas quedan ahi, el proximo
   recordatorio de pago le reclama tambien a los que quedaron en Pendiente de diciembre.
2. En el script, reemplazar las clases viejas de `SEMINARIOS` por las nuevas y revisar
   `CUPO` y `PAGO`. Guardar y correr **prepararPlanilla**, que crea la hoja vacia y rehace
   el Resumen.
3. **Implementar -> Administrar implementaciones -> lapiz -> Nueva version**.
4. En `index.html`, cambiar las cuatro tarjetas, el texto de arriba y las `<option>`. Las
   `<option>` tienen que ser identicas a las claves de `SEMINARIOS`.
5. Poner `data-inscripciones="abiertas"`, probar una inscripcion y publicar.

## La barra desplegable

El formulario no se ve al llegar: lo que se ve es una barra que dice "Anotarme a un
seminario". Se abre al tocarla, y tambien llega abierto cuando se entra por el menu de
arriba, por el pie o por un enlace directo a `agustindestribats.com/#seminarios`, que es
el que conviene mandar por WhatsApp o pegar en Instagram.

Si alguna vez se quiere que el formulario este abierto de entrada, en `index.html` se le
agrega la clase `abierto` al `<div class="panel-desplegable">` y se le pone
`aria-expanded="true"` al boton de la barra.

## Instalacion, paso a paso

**Con que cuenta de Google se hace.** Esto se publico desde la cuenta de Jonathan, y la
planilla se comparte con Agustin. Funciona perfecto, con una sola consecuencia: **los mails
salen de la cuenta que publica el script**, asi que la confirmacion al inscripto sale de la
direccion de Jonathan.

Por eso el script manda esa confirmacion firmada como "Agustin Destribats" y con
`MAIL_RESPUESTAS` apuntando al mail de Agustin: en la bandeja del inscripto figura el
nombre de Agustin, y si le da Responder, la respuesta le llega a el y no a Jonathan. Lo
unico que queda de Jonathan es la direccion, que casi nadie mira.

Si algun dia molesta, se apaga la confirmacion con `CONFIRMAR_AL_INSCRIPTO: false`, o se
pasa todo a la cuenta de Agustin (abajo esta como).

1. Entrar a [sheets.new](https://sheets.new) y ponerle de nombre `Inscripciones seminarios`.
   No hace falta crear ninguna columna: las crea el script la primera vez.

2. En el menu de la planilla: **Extensiones -> Apps Script**.

3. Borrar todo lo que aparece en el editor (`function myFunction() {}`) y pegar el
   contenido completo de `_docs/formulario-seminarios.gs`.

4. Guardar con el icono del disquete.

5. **Dejar la planilla armada.** En la barra de arriba del editor, donde dice el nombre de
   una funcion, elegir **prepararPlanilla** y tocar **Ejecutar**.

   La primera vez Google pide permisos: *Revisar permisos* -> elegir la cuenta -> aparece
   una pantalla de "Google no verifico esta aplicacion" -> *Configuracion avanzada* ->
   *Ir a Inscripciones seminarios (no seguro)* -> *Permitir*. Esa advertencia es normal: la
   aplicacion es propia, no esta en ningun directorio publico de Google.

   Al volver a la planilla ya tiene las dos hojas armadas, con los titulos, los anchos, los
   desplegables de pago y asistencia, y el Resumen. Mas abajo esta como queda.

   Este paso se puede repetir cuando sea: no borra inscripciones.

6. Arriba a la derecha: **Implementar -> Nueva implementacion**. Tocar el engranaje que
   dice "Seleccionar tipo" y elegir **Aplicacion web**. Despues:

   | Campo | Valor |
   |---|---|
   | Descripcion | `Inscripciones seminarios` |
   | Ejecutar como | **Yo** |
   | Quien tiene acceso | **Cualquier persona** |

   "Cualquier persona" es obligatorio: el formulario del sitio escribe sin que la persona
   inicie sesion en Google. Nadie puede leer la planilla por eso, solo mandar una
   inscripcion.

7. **Implementar**. Los permisos ya estan dados del paso 5, asi que esta vez no los
   vuelve a pedir.

8. Copiar la **URL de la aplicacion web**. Termina en `/exec`.

9. Pegar esa URL en `index.html`, en el `data-endpoint` del formulario:

   ```html
   <form id="formulario-seminario" class="row g-3" data-endpoint="https://script.google.com/macros/s/..../exec">
   ```

10. Las clases de diciembre ya estan cargadas en el formulario, no hay que tocar nada.
    Para cambiarlas en el futuro, mirar "Agregar o cambiar una clase" mas abajo.

11. Probar con una inscripcion de mentira y confirmar cuatro cosas: que aparecio la fila
    en la planilla, que la fila dice "Pendiente" y "Sin definir", que llego el mail de
    aviso y que llego la confirmacion. Mirar tambien que el Resumen cuente 1 inscripto.
    Despues borrar esa fila.

12. Recien ahi publicar: `git add`, `git commit`, `git push`.

## Agregar o cambiar una clase

Una clase vive en **dos lugares que tienen que decir exactamente lo mismo**:

1. La `<option>` del desplegable, en `index.html`.
2. La clave de `SEMINARIOS`, arriba del script de Google.

```html
<option>Sábado 19 de diciembre - 18:00 a 20:30</option>
```

```js
'Sábado 19 de diciembre - 18:00 a 20:30': {
  dias: ['sábado'],
  cuando: 'Sábado 19 de diciembre, de 18:00 a 20:30',
  donde: 'Faraday 5167, Ituzaingó',
  monto: 25000
},
```

`dias` es el que usa el cupo: lista los dias que esa opcion ocupa. La opcion de las dos
clases lleva `['sábado', 'domingo']`.

De ahi salen el horario, la direccion y el monto que van en el mail de confirmacion, y el
numero que se guarda en la columna Monto de la planilla.

**Si las dos no coinciden letra por letra**, con los mismos acentos y el mismo guion, la
inscripcion se RECHAZA y la persona ve "Esa clase no esta abierta". Es a proposito: sin
esa validacion, cualquiera puede mandar un POST con el texto que quiera y ese texto
termina en la planilla, en el Resumen y adentro de un mail que sale de la cuenta. Copiar
y pegar entre los dos lados, y despues probar una inscripcion.

Despues de cambiar el script hay que volver a implementar, como dice al final.

Las clases cargadas hoy:

| Clase | Horario | Donde | Monto |
|---|---|---|---|
| Sabado 19 de diciembre | 18:00 a 20:30 | Faraday 5167, Ituzaingo | $25.000 |
| Domingo 20 de diciembre | 10:30 a 12:30 | Faraday 5167, Ituzaingo | $25.000 |
| Las dos clases | sabado y domingo | Faraday 5167, Ituzaingo | $50.000 |

Cada clase vale $25.000, asi que las dos salen $50.000. Hay 40 lugares por dia. La tercera opcion existe para que
el que va los dos dias se anote una sola vez y con el monto correcto, y de paso para saber
cuanta gente hay en el tatami cada jornada.

El alias para transferir esta en `PAGO`, arriba del script, y sale en el mail de
confirmacion. **No esta en la pagina**: la web muestra el monto, el alias se lo lleva solo
el que se anoto.

## Como queda la planilla

La arma el script, no se toca a mano. Son dos hojas.

### Resumen

La primera que se ve al abrir. Una fila por seminario, y se actualiza sola:

| Seminario | Inscriptos | Pagaron | Falta cobrar | Recaudado | Presentes | Ausentes |
|---|---|---|---|---|---|---|
| Cordoba Capital - 6 de diciembre | 24 | 19 | 5 | $190.000 | 22 | 2 |

Son formulas, no numeros escritos: cada vez que entra una inscripcion o que Agustin marca
un pago, la fila se recalcula sola. Los seminarios aparecen solos a medida que alguien se
anota a cada uno.

### Inscripciones

Una fila por persona, en este orden:

| Col | Columna | Quien la completa |
|---|---|---|
| A | Fecha de registro | El script, con fecha de verdad: se puede ordenar y filtrar por periodo |
| B | Seminario | El formulario |
| C | Nombre y apellido | El formulario |
| **D** | **Pago** | **Agustin**, desplegable: Pendiente / Pagó / Exento |
| **E** | **Monto** | **Agustin**, formateado como plata |
| **F** | **Asistencia** | **Agustin**, desplegable: Sin definir / Presente / Ausente |
| G a Q | Edad, peso, email, telefono, club, experiencia, datos del adulto, observaciones | El formulario |
| **R** | **Notas** | **Agustin**, texto libre |
| **S** | **Último recordatorio** | **El script**, cuando manda un recordatorio de pago |

Las tres columnas de gestion que mas se usan estan pegadas al nombre a proposito: marcar pagos y
asistencia no deberia obligar a scrollear por catorce columnas de datos.

Ademas:

- **Pago y asistencia se pintan solos.** Pagó y Presente quedan en verde, Pendiente en
  amarillo, Ausente en rojo, Exento y Sin definir en gris. Se ve de un vistazo quien
  falta.
- **Son desplegables, no texto libre.** No se puede escribir cualquier cosa, asi que el
  Resumen nunca cuenta mal por un "pago" escrito distinto.
- **Toda inscripcion nueva entra como Pendiente y Sin definir**, lista para marcar.
- **El titulo y las tres primeras columnas quedan fijas** al scrollear.
- **La fila de titulos tiene filtro**, para ver un solo seminario a la vez.

Una cosa que no se ve pero importa: el script **nunca escribe en las columnas de gestion
lo que venga del formulario**. Aunque alguien arme un envio a mano diciendo que ya pago,
la fila entra igual como Pendiente. Esas tres columnas son de Agustin y de nadie mas.

## Recordatorios de pago

La planilla tiene un menu propio, **Seminarios**, arriba al lado de Ayuda. Aparece al
abrirla; si no esta, cerrar la pestaña y volver a abrir la planilla.

| Opcion | Que hace |
|---|---|
| **Ver a quien le falta pagar** | Lista en pantalla quien debe y cuanto. No manda nada |
| **Mandar recordatorios de pago** | Escribe a todos los que tienen el pago en Pendiente |
| **Rearmar la planilla** | Vuelve a dejar columnas, titulos y formatos como corresponde |

Antes de mandar nada muestra la lista de quienes lo van a recibir y pide confirmacion. Al
terminar avisa cuantos salieron y escribe la fecha en la columna **Último recordatorio**.

**Los mails salen de la cuenta de quien toca el menu.** Si lo toca Agustin desde su cuenta,
salen de su direccion, que es lo ideal. La primera vez que lo use le va a pedir permisos,
igual que a Jonathan cuando instalo el script.

**A quien NO le llega:**

- a los que figuran como Pagó o Exento,
- a los que ya recibieron uno hace menos de 3 dias (`DIAS_ENTRE_RECORDATORIOS`),
- a los que tienen el mail mal escrito.

**Una persona, un mail.** Se agrupa por direccion de correo, no por fila. Si alguien se
anoto dos veces al mismo seminario recibe un solo recordatorio y por el monto de una sola
clase: nadie va dos veces al mismo seminario. Si en cambio se anoto al sabado y al domingo
por separado, el mail lista las dos y suma los $50.000. La fecha del recordatorio se
escribe en todas sus filas.

Si se llega al limite diario de Gmail, los que quedaron afuera se avisan en el cartel
final y se les puede mandar al dia siguiente: no quedan marcados como avisados.

## Compartir la planilla con Agustin

En la planilla, boton **Compartir** arriba a la derecha, el mail de Agustin, permiso
**Editor**. Asi puede marcar quien pago y quien asistio desde los desplegables de las
columnas D, E y F, y escribir lo que quiera en Notas.

Dos cosas que conviene avisarle:

- **Que no entre a Extensiones -> Apps Script.** El script esta publicado desde otra
  cuenta; si el lo vuelve a implementar desde la suya, la URL cambia y el formulario de la
  pagina deja de guardar sin avisar.
- **Que no mueva ni borre columnas.** El script escribe siempre en las primeras dieciocho,
  en ese orden. Si se borra o se mueve una, las inscripciones nuevas empiezan a caer en la
  columna equivocada y el Resumen cuenta mal. Para pagos, asistencia y comentarios ya
  estan Pago, Monto, Asistencia y Notas; si hiciera falta una columna mas, va al final,
  despues de Notas, y ahi el script ni la toca.

## Si despues lo quieren pasar a la cuenta de Agustin

Son tres pasos, en este orden:

1. En la planilla: **Compartir -> Transferir propiedad** al mail de Agustin.
2. Desde la cuenta de el, en la planilla ya propia: **Extensiones -> Apps Script**, y
   publicar de nuevo como dice el paso 5 de la instalacion.
3. Esa implementacion nueva da una **URL distinta**, que hay que pegar en el
   `data-endpoint` de `index.html` y volver a publicar el sitio. Hasta que se haga ese
   cambio, el formulario sigue escribiendo por la implementacion vieja.

Las inscripciones que ya estaban no se pierden en ningun momento: viven en la planilla,
que no se toca.

## Seguridad

La URL del script es publica y recibe POST de cualquiera, igual que la de cualquier
formulario web. Eso no se puede evitar: el formulario tiene que escribir sin que la
persona inicie sesion en Google. Lo que si se hace es que un POST armado a mano no sirva
para nada util.

**Lo que esta cubierto:**

| Ataque | Que lo frena |
|---|---|
| Inyeccion de formulas en la planilla | Todo texto que empiece con `=` `+` `-` `@` entra con una comilla adelante, o sea como texto |
| Mandar correo a terceros desde la cuenta | Tope de 60 mails por hora, y la clase tiene que ser una de la lista |
| Inventar clases para ensuciar el Resumen | La clase se valida contra `SEMINARIOS`; si no esta, se rechaza |
| Marcarse como pago solo | Pago, Monto, Asistencia y Notas nunca toman lo que venga del formulario |
| Campos gigantes | Se cortan en 200 caracteres, 1000 las observaciones |
| Robots de spam | El campo trampa escondido |
| Mails a direcciones invalidas | Se valida que haya arroba y dominio con punto |

La inyeccion de formulas era real y estaba probada contra el endpoint: mandando `=1+1` en
el campo nombre, la celda guardaba la formula. Con eso alguien podia mandar un
`=IMPORTXML(...)` y, apenas Agustin abria la planilla, Google salia a buscar esa direccion
y se llevaba los datos de todos los inscriptos.

**Lo que no esta cubierto, y por que:**

- **Nadie impide que alguien mande 500 inscripciones falsas.** Se pueden borrar, y los
  mails se cortan solos a los 60 por hora. Para frenarlo del todo haria falta un captcha,
  que agrega friccion a todos para un problema que todavia no existe.
- **El tope de mails no frena la inscripcion.** Si se pasa, la fila se guarda igual y lo
  unico que no sale son los mails. Se prefiere perder un aviso antes que una inscripcion.
- **La planilla no se puede leer desde la URL del script.** Lo unico que contesta un GET
  es que el formulario esta activo.

## Cosas que conviene saber

**Si se cambia el codigo del script**, no alcanza con guardar: hay que ir a
**Implementar -> Administrar implementaciones**, tocar el lapiz, en "Version" elegir
**Nueva version** y volver a implementar. La URL no cambia. Si en lugar de eso se crea una
implementacion nueva desde cero, la URL cambia y hay que actualizarla en `index.html`.

**Formato de la planilla y codigo son dos cosas distintas.** Para cambiar columnas,
anchos, colores o las opciones de los desplegables se edita `COLUMNAS`, se guarda y se
corre **prepararPlanilla** otra vez desde el editor: eso solo no necesita volver a
implementar. Volver a implementar hace falta cuando se cambia lo que pasa con una
inscripcion nueva (el cupo, los mails, las validaciones).

**El cupo son 40 lugares por dia**, en `CUPO`. Se cuenta por DIA y no por opcion del
desplegable, que no es lo mismo: el que elige "Las dos clases" ocupa un lugar el sabado y
otro el domingo. Si se contara por opcion, un cupo de 40 dejaria entrar 40 al sabado mas
40 a las dos clases, o sea 80 personas el sabado.

Cuando un dia se llena, el que quiera ese dia ve "Ya no quedan lugares para el sabado" y
lo manda a WhatsApp; el otro dia sigue abierto. El que quiere las dos clases necesita
lugar en los dos dias. Con `CUPO: 0` no hay limite.

**El mail de confirmacion al inscripto** se apaga poniendo `CONFIRMAR_AL_INSCRIPTO: false`.

**Limite de mails:** una cuenta de Gmail comun puede mandar 100 mails por dia desde Apps
Script. Cada inscripcion usa dos. Si un dia se llega al limite, las inscripciones se siguen
guardando en la planilla igual; lo unico que falta son los avisos.

**Spam.** La URL del script es publica, como la de cualquier formulario web. El formulario
tiene un campo trampa escondido que los robots completan y las personas no: cuando viene
lleno, el script descarta el envio sin guardarlo. Eso frena a los robots comunes. Si
alguna vez entra basura a mano, se puede sumar un control mas.

**Si se quiere cambiar el mail de aviso**, es `MAIL_AVISO` arriba del script, y despues hay
que volver a implementar como dice mas arriba.
