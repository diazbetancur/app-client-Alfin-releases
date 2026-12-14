# ALFIN — aplicación del cliente

Aquí se publican las versiones de prueba de la aplicación **del cliente final**
de ALFIN, para instalar en Android.

## Qué es

Es la aplicación **para el cliente**: la persona que tiene un crédito con ALFIN
y quiere consultarlo desde su teléfono.

**No es la aplicación operativa.** La operativa es la que usan asesores, jefes
de agencia y el resto del equipo para gestionar visitas, clientes y solicitudes.
Son dos aplicaciones distintas, con dos instaladores distintos.

> **Las dos se pueden tener instaladas a la vez** en el mismo teléfono. No se
> pisan, no comparten sesión y cada una tiene su propio icono. Si usas las dos,
> no hace falta desinstalar ninguna.

## Ambiente

Esta versión apunta al **ambiente de pruebas**, no al real.

Lo que se haga aquí no afecta a ningún cliente ni a ningún crédito de verdad, y
tampoco se guarda en el sistema que usa ALFIN todos los días.

**Cómo saber que tienes la de pruebas**: debajo del icono dice
**"Alfin Cliente QA"**. La versión real dirá solo "Alfin". Si no dice QA, no es
esta y no deberías usarla para probar.

> ### ⚠️ No uses documentos de identidad de personas reales
>
> El registro crea una cuenta a partir de un número de documento. **Inventa uno**
> para probar, o usa los de prueba que te hayan dado.
>
> No uses el tuyo, ni el de un familiar, ni el de un cliente. Aunque sea el
> ambiente de pruebas, queda registrado, y no hay forma de borrarlo desde la
> aplicación.

## Qué se puede probar

Esto es lo que está construido y funcionando:

- **Crear una cuenta** con un documento nuevo, tu nombre, un correo, una
  contraseña y la agencia que te corresponda.
- **Entrar** con el correo y la contraseña que registraste.
- **Seguir dentro** al cerrar y volver a abrir la aplicación, sin escribir la
  contraseña otra vez.
- **Inicio**: un resumen de tus créditos vigentes —los que estás pagando—, con
  un botón para ver todos tus créditos.
- **Mis créditos**: la lista de todos tus créditos, con el producto, el número,
  la fecha, el monto y el estado de cada uno. Desliza la lista hacia abajo para
  actualizarla. Toca un crédito para ver su detalle.
- **Detalle del crédito** *(nuevo en 1.2.0, sin comprobar todavía en un
  teléfono)*: **"Para cancelar el crédito hoy"**, **"Vencido a la fecha"**, la
  **próxima cuota** y, debajo, los **"Movimientos"**: los pagos registrados.
- **Ver tu perfil**: nombre, documento, correo y teléfono. Es solo de consulta,
  no se puede editar.
- **Pedir el cambio de contraseña** desde "¿Olvidaste tu contraseña?": la
  aplicación envía la solicitud y el correo llega. **El enlace del correo todavía
  no funciona** (ver más abajo).
- **Cerrar sesión**, con su confirmación antes.

## Las cifras de pago del detalle: sin comprobar y por confirmar

Desde la versión 1.2.0, el detalle de cada crédito muestra **"Para cancelar el
crédito hoy"**, **"Vencido a la fecha"**, la próxima cuota y los movimientos.
Dos cosas que hay que saber al probarlo:

- **Nadie lo ha visto funcionar todavía en un teléfono.** Sale de dos servicios
  que el equipo del sistema habilitó el 26 de noviembre, y se construyó a partir
  de su descripción por escrito. Si algo dice "No disponible" o da error en un
  crédito que estás pagando, repórtalo.
- **Qué significa cada cifra es una interpretación nuestra**, pendiente de
  confirmar con el equipo del sistema. Si una cifra no cuadra con lo que sabes
  del crédito, repórtalo, y no se la enseñes a un cliente real como definitiva.

Lo que sigue igual:

- En **"Mis créditos"**, el importe de cada crédito es el **monto del crédito**,
  y así está rotulado. **No es lo que debes.** Las cifras de pago solo están en
  el detalle.
- El inicio **no muestra ningún total**: sumar montos y ponerlo arriba se leería
  como "lo que debes", y no lo es.

## Qué no depende de la aplicación

Estas funciones no existen todavía **en el sistema**, no en la aplicación. No se
muestran porque no habría nada detrás:

- **Actualizar tus datos de contacto** (teléfono, dirección, correo).
- **Solicitar un crédito nuevo** desde la aplicación.
- **Promociones.**
- **Cerrar sesión en el servidor**: al cerrar sesión se borran los datos del
  teléfono, que es lo que se puede hacer desde aquí.

Y una que existe pero **está rota en el sistema**:

- **El enlace para cambiar la contraseña.** La aplicación envía la solicitud y el
  correo llega, pero el enlace del correo apunta a una dirección interna del
  servidor y **no abre nada** en el teléfono. Es una configuración del sistema,
  no de la aplicación, y ya está reportada. Cuando se corrija, funcionará con esta
  misma versión, sin instalar nada nuevo.

## Antes de reportar: cosas que son así a propósito

Estas llaman la atención y **no son fallos**. Si las reportas, nadie va a poder
arreglarlas, porque están bien como están:

- **"Vencido a la fecha" dice L 0.00.** En un crédito que estás pagando, quiere
  decir que estás al día. No es un dato que falte.
- **Un crédito ya pagado no muestra cifras**, solo "Este crédito ya está
  pagado".
- **Algunos créditos dicen "Sin número asignado".** El sistema todavía no les ha
  dado número. Pasa también con créditos que ya avanzaron de estado.
- **"Verificado" no quiere decir "aprobado".** Los nombres de los estados vienen
  del sistema tal cual. "Verificado" solo significa que la solicitud pasó la
  verificación; todavía puede no desembolsarse.
- **El enlace del correo para cambiar la contraseña no abre.** Es del sistema
  (ver arriba).
- **El registro no pide teléfono ni dirección.** No es un campo que se haya
  olvidado: el servicio que crea la cuenta no recibe esos datos, así que pedirlos
  sería pedir algo que después se pierde.
- **El nombre se guarda en mayúsculas.** Escribas como escribas —"Juan Pérez"—,
  el perfil lo mostrará en mayúsculas ("JUAN PÉREZ"). Lo convierte el servidor al
  guardarlo, no la aplicación. Mostrarlo de otra forma sería enseñar algo
  distinto de lo que está guardado.

## Qué sí conviene reportar

Lo mismo que en la aplicación operativa:

- **Textos que no se entienden** o que dicen algo distinto de lo que pasa.
- **Botones que no hacen nada visible** al tocarlos, o que no se sabe si
  funcionaron.
- **Errores sin explicación**: un aviso que no dice qué pasó ni qué hacer.
- **Bloqueos**: la aplicación se cierra sola, se queda cargando sin parar, o te
  deja atascado en una pantalla sin salida.

Al reportar ayuda mucho decir: **qué estabas haciendo**, **qué esperabas que
pasara** y **qué pasó**. Una captura de pantalla vale por media explicación.

## Instalación

1. Descarga el archivo `.apk` de la sección **Releases**.
2. Ábrelo desde el teléfono.
3. Android va a avisar de que la aplicación viene de fuera de la tienda. Hay que
   permitir la instalación desde el navegador o el gestor de archivos que estés
   usando; el teléfono te ofrece el atajo para hacerlo.
4. Se instala junto al resto de aplicaciones, con su propio icono.

Si ya tenías una versión anterior instalada, esta se instala encima y conserva
la sesión. Si el teléfono se niega, desinstala la anterior, vuelve a intentarlo
y avísanos.
