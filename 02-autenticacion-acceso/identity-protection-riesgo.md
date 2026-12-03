# Identity Protection: políticas de riesgo

- **Área del SC-300:** Implementar y administrar la autenticación y el acceso
- **Licencia usada:** Entra ID P2 (prueba activa)

## Qué quería conseguir

Ver cómo Identity Protection detecta un inicio de sesión de riesgo, probar una directiva de acceso condicional basada en el riesgo del inicio de sesión, marcar a un usuario como comprometido y comprobar cómo una directiva de riesgo de usuario lo obliga a cambiar la contraseña y corrige el riesgo.

## Requisitos previos

- Entra ID P2
- Un usuario de prueba, `lab.user02`, con licencia y con la verificación en dos pasos ya registrada del laboratorio de SSPR: las directivas de riesgo la exigen, y sin ella el usuario no podría corregir su riesgo
- La cuenta de emergencia excluida de las directivas
- Tor Browser, descargado de su web oficial, para simular un inicio de sesión desde una dirección IP anónima
- La directiva de bloqueo por ubicación del laboratorio anterior en modo solo informe, para que no me bloqueara durante las pruebas con Tor

Las dos directivas de este laboratorio se dirigen solo a `lab.user02`. Una directiva de riesgo mal configurada puede afectar a más usuarios de los previstos.

## Pasos

### 1. Mirar el estado inicial

Antes de hacer nada, revisé el apartado ID Protection: el panel de información, los usuarios de riesgo y los inicios de sesión de riesgo.

![Panel de información de ID Protection](img/idp-01.png)

![Usuarios de riesgo antes de las pruebas](img/idp-02.png)

![Inicios de sesión de riesgo antes de las pruebas](img/idp-03.png)

### 2. Generar un inicio de sesión de riesgo

Microsoft documenta un método sencillo para simular un riesgo: entrar con el navegador Tor, que da una dirección IP anónima. Abrí `myapps.microsoft.com` con Tor y entré con `lab.user02`. No me pidió verificación en dos pasos, porque ninguna directiva se lo exigía todavía.

![Pantalla de mantener la sesión iniciada, en Tor](img/idp-04a.png)

![Mis aplicaciones abierto desde Tor](img/idp-04b.png)

### 3. Crear la directiva de riesgo de inicio de sesión

Entra ID → Acceso condicional → Directivas → Nueva directiva, con el nombre `CA-Riesgo-inicio-sesion-MFA`. En usuarios incluí solo a `lab.user02`.

![Usuario incluido en la directiva](img/idp-05a.png)

Excluí la cuenta de emergencia.

![Cuenta de emergencia excluida](img/idp-05b.png)

En la condición de riesgo de inicio de sesión marqué los niveles alto y medio.

![Condición de riesgo de inicio de sesión](img/idp-06.png)

Como control de concesión, exigir la intensidad de autenticación multifactor.

![Control de concesión](img/idp-07.png)

La dejé primero en modo solo informe.

![Directiva creada en la lista](img/idp-08.png)

### 4. Ver la detección

Pasado un rato, el acceso desde Tor apareció en las detecciones de riesgo de ID Protection como una detección de tipo dirección IP anónima.

![Lista de detecciones de riesgo](img/idp-09.png)

![Detalle de la detección de riesgo](img/idp-10.png)

### 5. Probar la directiva con el riesgo activo

Con la directiva en modo solo informe volví a entrar desde Tor. El acceso funcionó sin más, y el registro anota lo que habría exigido la directiva.

![Registros de inicio de sesión en modo solo informe](img/idp-11a.png)

![Pestaña Acceso condicional del registro](img/idp-11b.png)

Después activé la directiva.

![Aviso de directiva actualizada](img/idp-11c.png)

Repetí el inicio de sesión desde Tor. Esta vez, Entra me pidió aprobar la solicitud en la aplicación de autenticación e introducir el número que mostraba la pantalla.

![Solicitud de verificación con número](img/idp-12a.png)

Después de la verificación apareció una pantalla de clave de paso que Tor no admite. Al pulsar Cancelar, el inicio de sesión continuó.

![Pantalla de clave de paso no registrada](img/idp-12b.png)

![Mis aplicaciones abierto tras la verificación](img/idp-12c.png)

En los registros quedó anotado el inicio de sesión, con sus detalles de autenticación y el resultado de la directiva.

![Lista de registros con la directiva activa](img/idp-13a.png)

![Detalles de autenticación del registro](img/idp-13b.png)

![Pestaña Acceso condicional del registro](img/idp-13c.png)

### 6. Marcar al usuario como comprometido

Para probar el riesgo de usuario sin esperar a una detección, hay una acción de administrador: marcar al usuario como comprometido. En Usuarios de riesgo, `lab.user02` aparecía con riesgo medio.

![Usuarios de riesgo antes de actuar](img/idp-14.png)

Seleccioné al usuario y elegí confirmar que estaba comprometido.

![Usuario seleccionado y acción elegida](img/idp-15a.png)

El aviso indica que el flujo puede tardar varios minutos en completarse.

![Aviso de confirmación iniciada](img/idp-15b.png)

Tras unos minutos, el riesgo del usuario pasó de medio a alto.

![Usuario con riesgo alto](img/idp-16.png)

### 7. Crear la directiva de riesgo de usuario

Nueva directiva, `CA-Riesgo-usuario-cambio-contrasena`. En usuarios incluí a `lab.user02` y excluí el grupo de emergencia.

![Usuario incluido](img/idp-17a.png)

![Grupo de emergencia excluido](img/idp-17b.png)

En la condición de riesgo de usuario marqué solo el nivel alto.

![Condición de riesgo de usuario](img/idp-18.png)

Como control de concesión, exigir el cambio de contraseña, al que el portal suma la verificación en dos pasos.

![Control de concesión](img/idp-19.png)

La activé.

![Directiva activada](img/idp-20a.png)

![Aviso de directiva creada](img/idp-20b.png)

![Lista de directivas](img/idp-20c.png)

### 8. Probar la corrección del riesgo

En una ventana de incógnito, sin Tor, entré con `lab.user02` en `myapps.microsoft.com`. Primero me pidió la verificación en dos pasos, con el mismo número en pantalla.

![Solicitud de verificación](img/idp-21.png)

Después me obligó a cambiar la contraseña.

![Pantalla para actualizar la contraseña](img/idp-22.png)

![Mis aplicaciones abierto al terminar](img/idp-23.png)

Al cambiar la contraseña, el riesgo del usuario quedó corregido y ya no figura entre los usuarios de riesgo.

![Usuarios de riesgo tras la corrección](img/idp-24.png)

En los registros de inicio de sesión se ve la corrección.

![Registros de inicio de sesión](img/idp-25.png)

En el evento interrumpido, la directiva de riesgo de usuario aparece con el control `MfaAndChangePassword` y el resultado Error: se cumplían sus condiciones, pero los controles de concesión aún no estaban satisfechos.

![Acceso condicional del evento interrumpido](img/idp-26a.png)

En los eventos posteriores todas las directivas figuran como No aplicado, porque el riesgo ya estaba corregido.

![Acceso condicional del evento posterior](img/idp-26b.png)

### 9. Limpiar

Al terminar, desactivé las dos directivas de este laboratorio y dejé las demás como estaban.

![Lista final de directivas](img/idp-27.png)

## Cómo comprobé que funciona

- Sin directiva, el acceso desde Tor entró sin que se pidiera nada
- Con la directiva de riesgo de inicio de sesión activa, el mismo acceso pidió verificación en dos pasos
- Al confirmar al usuario como comprometido, su riesgo pasó a alto
- Con la directiva de riesgo de usuario, `lab.user02` tuvo que verificarse y cambiar la contraseña, y su riesgo quedó corregido

## Qué me falló o me costó entender

**El riesgo del usuario tardó unos minutos en actualizarse.** Tras confirmar al usuario como comprometido, el aviso decía que el flujo podía tardar varios minutos, y en mi caso el riesgo tardó un par de minutos en pasar de medio a alto. Hasta que cambia, una directiva que solo actúe con riesgo alto no se aplica.

**Con la directiva en solo informe, no se pidió nada.** El acceso desde Tor funcionó sin verificación, y solo al activarla me pidió el segundo paso. Es lo esperado, pero conviene recordarlo al probar.

**Una pantalla de clave de paso que Tor no admite.** Tras la verificación apareció un aviso que dice que el navegador no admite claves de paso. No era obligatoria: al cancelar, el inicio de sesión continuó. Microsoft está empujando las claves de paso como forma de inicio de sesión por defecto.

**El resultado "Error" del registro no es un fallo.** En la pestaña de acceso condicional, Error indica que se cumplían las condiciones de la directiva y los controles de concesión todavía no estaban satisfechos. Es el inicio de sesión interrumpido hasta que el usuario corrige su riesgo, y los posteriores salen como No aplicado.

**Las directivas se habilitan "en unos minutos".** Los avisos al activarlas lo indican.

## Qué haría distinto en un entorno real

- Para el riesgo de usuario, usaría **Requerir la corrección de riesgos** en vez de exigir el cambio de contraseña a mano. Es lo que recomienda hoy Microsoft, y aplica la corrección adecuada según el tipo de riesgo. Yo usé el cambio de contraseña, que genera el control `MfaAndChangePassword`.
- Pondría las directivas de riesgo sobre todos los usuarios, con las cuentas de emergencia excluidas, después de probarlas en modo solo informe.
- Revisaría con frecuencia la lista de usuarios de riesgo, y no solo cuando algo falla.
- Marcaría a un usuario como comprometido solo cuando de verdad lo estuviera, porque eso fuerza el riesgo a alto.
- Me aseguraría de que los usuarios tengan registrada la verificación en dos pasos antes de aplicar estas directivas: sin ella no pueden corregir su propio riesgo.

## Enlaces

- [Simular detecciones de riesgo en Identity Protection (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-simulate-risk)
- [Configurar las directivas de riesgo (Microsoft Learn)](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Dar comentarios sobre el riesgo en Identity Protection (Microsoft Learn)](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-risk-feedback)
