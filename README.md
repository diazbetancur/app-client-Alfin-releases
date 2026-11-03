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
- **Ver tu perfil**: nombre, documento, correo y teléfono. Es solo de consulta,
  no se puede editar.
- **Pedir el cambio de contraseña** desde "¿Olvidaste tu contraseña?": la
  aplicación envía la solicitud y el correo llega. **El enlace del correo todavía
  no funciona** (ver más abajo).
- **Cerrar sesión**, con su confirmación antes.

## Lo que "Mis créditos" y el inicio NO muestran, y por qué

**No muestran cuánto debes, ni tus cuotas, ni la fecha de tu próximo pago.**

No es una pantalla a medias. El sistema de ALFIN, cuando la aplicación le pide
tus créditos, **solo entrega** el número, el estado, una fecha, el producto y el
monto con el que se otorgó cada crédito. **No entrega el saldo pendiente, ni las
cuotas, ni las fechas de pago, ni los pagos que ya hiciste** —ni siquiera de un
crédito ya pagado—. La aplicación no puede mostrar lo que el sistema no le da, y
calcularlo por su cuenta sería inventarlo.

Por eso:

- El importe que ves es el **monto del crédito**, y así está rotulado. **No es lo
  que debes.**
- El inicio **no muestra ningún total**: sumar montos y ponerlo arriba se leería
  como "lo que debes", y no lo es.
- En el detalle de cada crédito hay un aviso, **"Pagos de tu crédito"**, que lo
  explica y dice que tu agencia te puede dar esa información.
- **No hay pestaña de movimientos** en el detalle. Sin pagos que mostrar, sería
  una pestaña vacía para siempre.

Esto ya se pidió al equipo del sistema. Cuando lo entregue, se añade a la
aplicación.

## Qué no depende de la aplicación

Estas funciones no existen todavía **en el sistema**, no en la aplicación. No se
muestran porque no habría nada detrás:

- **Saldo, cuotas y pagos de tus créditos** (ver el apartado anterior).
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

- **No se ve el saldo, ni las cuotas, ni la próxima fecha de pago.** El sistema no
  los entrega (ver arriba).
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
la sesión.
