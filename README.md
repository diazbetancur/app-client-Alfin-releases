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
- **Ver tu perfil**: nombre, documento, correo y teléfono. Es solo de consulta,
  no se puede editar.
- **Cerrar sesión**, con su confirmación antes.

## Qué todavía no está construido

**"Mis créditos" y el panel de inicio.** Las dos pantallas existen pero avisan de
que la información aún no está disponible.

No es un descuido ni una pantalla a medias. La razón:

> Para mostrar un crédito hay que saber exactamente cómo llegan sus datos: cómo
> se llama cada dato, en qué formato viene la fecha, cómo se escribe el monto,
> qué valores puede tener el estado. **El servicio que entrega los créditos se
> probó y respondió sin ningún crédito dentro**, así que esa información no se
> ha podido ver todavía.
>
> Construirlo ahora significaría adivinar esos nombres y formatos. Si se
> adivinan mal, la pantalla muestra datos equivocados —un saldo que no es, una
> fecha corrida— y eso es peor que no mostrar nada, porque parece correcto.

**Se construye en cuanto haya una cuenta de prueba que tenga al menos un
crédito.** Es lo único que falta: con un crédito real que mirar, se ve cómo
llegan los datos y se hace la pantalla.

## Qué no depende de la aplicación

Estas funciones no existen todavía **en el sistema**, no en la aplicación. No se
muestran porque no habría nada detrás:

- **Actualizar tus datos de contacto** (teléfono, dirección, correo).
- **Ver el historial de pagos**: se puede consultar el saldo, pero no el detalle
  de lo que ya se pagó.
- **Solicitar un crédito nuevo** desde la aplicación.
- **Promociones.**
- **Cerrar sesión en el servidor**: al cerrar sesión se borran los datos del
  teléfono, que es lo que se puede hacer desde aquí.

## Antes de reportar: dos cosas que son así a propósito

Estas dos llaman la atención y **no son fallos**. Si las reportas, nadie va a
poder arreglarlas, porque están bien como están:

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
