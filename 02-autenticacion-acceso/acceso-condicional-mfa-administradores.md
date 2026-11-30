# Acceso condicional: MFA para administradores

- **Área del SC-300:** Implementar y administrar la autenticación y el acceso
- **Licencia usada:** Entra ID P2 (prueba activa)

## Qué quería conseguir

Una directiva que exija verificación en dos pasos a quien tenga un rol de administrador. La probé primero en modo solo informe, después activada, y por último comprobé que a un usuario sin rol de administrador no le afecta.

## Requisitos previos

- Los valores predeterminados de seguridad desactivados, porque son incompatibles con el acceso condicional
- Una cuenta de emergencia, excluida de la directiva
- Un usuario de prueba, `lab.user01`, con un rol de administrador y la verificación en dos pasos ya registrada
- Una ventana de incógnito para iniciar sesión como `lab.user01` sin cerrar mi sesión de administrador

## Pasos

### 1. Desactivar los valores predeterminados de seguridad

Estaban activados. No se pueden usar a la vez que el acceso condicional, así que los deshabilité, indicando como motivo que mi organización usa acceso condicional.

![Valores predeterminados de seguridad activados](img/ca-00-seguridad-activada.png)

![Opciones y motivo para deshabilitarlos](img/ca-01-valores-opciones.png)

![Aviso de valores predeterminados deshabilitados](img/ca-02-seguridad-desactivada.png)

### 2. Ver qué directivas había

Protección → Acceso condicional → Directivas. No había ninguna: en lugar de una lista aparece una pantalla de bienvenida con ejemplos.

![Pantalla de directivas sin ninguna directiva](img/ca-03-directivas-actuales.png)

### 3. Preparar la cuenta de emergencia

Creé un usuario solo en la nube, `emergencia01`, con una contraseña larga, y le asigné el rol de Administrador global.

![Formulario de creación del usuario de emergencia](img/ca-04-crear-usuario-emergencia.png)

![Usuario de emergencia creado](img/ca-05-usuario-creado.png)

![Aviso de rol asignado](img/ca-06-rol-asignado.png)

Después lo metí en un grupo de seguridad, `GRP-Emergencia`, para poder excluirlo de la directiva.

![Nuevo grupo con el usuario de emergencia](img/ca-07-nuevo-grupo-con-usuario-emergencia.png)

![Aviso de grupo creado](img/ca-08-grupo-creado.png)

### 4. Preparar a lab.user01

Le asigné el rol de Administrador del departamento de soporte técnico, como en el laboratorio de roles. Ya tenía la verificación en dos pasos registrada.

![Aviso de rol asignado a lab.user01](img/ca-09-asignacion-rol.png)

### 5. Crear la directiva

Protección → Acceso condicional → Directivas → Nueva directiva. La llamé `CA-Admins-MFA`.

En usuarios incluí los roles de administrador que quería proteger, entre ellos Administrador global y el del departamento de soporte técnico.

![Roles de administrador incluidos](img/ca-10-nueva-directiva-usuarios.png)

Excluí el grupo de la cuenta de emergencia.

![Grupo excluido](img/ca-11-nueva-directiva-grupo.png)

En recursos de destino elegí todos los recursos.

![Recursos de destino](img/ca-12-nueva-directiva-recursos.png)

Como control de concesión, exigir la fuerza de autenticación multifactor, y la dejé en modo solo informe.

![Control de concesión](img/ca-13-nueva-directiva-conceder.png)

![Directiva creada en la lista](img/ca-14-directiva-creada.png)

### 6. Comprobarla con What If

La herramienta What If evalúa qué directivas se aplicarían a un usuario sin hacer un inicio de sesión real. Con `lab.user01`, que tiene el rol, la directiva aparece entre las que se aplicarían, con el estado solo informe.

![Datos de la evaluación](img/ca-15-what-if.png)

![Resultado con el rol](img/ca-16-resultado-con-rol.png)

Con un usuario sin rol de administrador, la directiva no se aplica.

![Resultado sin el rol](img/ca-17-what-if-sin-rol.png)

### 7. Probar en modo solo informe

Las pruebas con `lab.user01` las hice entrando en `myapps.microsoft.com`, y no en el portal de Entra, porque Microsoft ya exige verificación en dos pasos en los portales de administración, y eso se habría mezclado con el efecto de mi directiva.

En modo solo informe, `lab.user01` entró solo con la contraseña, sin que le pidieran nada más.

![Pantalla tras iniciar sesión sin verificación en dos pasos](img/ca-18a-inicio-sesion-sin-mfa.png)

![Mis aplicaciones abierto](img/ca-18b-inicio-sesion-sin-mfa.png)

En el registro de inicio de sesión, la pestaña Acceso condicional muestra `CA-Admins-MFA` con el resultado "Solo informe: se requiere una acción del usuario": la directiva se aplica, pero en este modo solo anota lo que habría pasado.

![Lista de registros de inicio de sesión](img/ca-19a-registro-solo-informe.png)

![Pestaña Acceso condicional del evento](img/ca-19b-registro-solo-informe.png)

### 8. Activar la directiva

Cambié el estado de solo informe a activado. El aviso indica que la directiva se habilitará en unos minutos, pero en mi caso se habilitó al momento.

![Aviso de directiva actualizada](img/ca-20-directiva-habilitada.png)

### 9. Probar con la directiva activada

Al iniciar sesión de nuevo con `lab.user01`, Entra le pidió el código de la aplicación de autenticación antes de dejarle entrar.

![Solicitud del código de verificación](img/ca-21-inicio-sesion-con-mfa.png)

![Lista de registros de inicio de sesión con la directiva activada](img/ca-22a-registro-inicio-sesion-mfa.png)

![Detalle del registro, pestaña Acceso condicional](img/ca-22b-registro-inicio-sesion-mfa.png)

### 10. El contraste: sin rol de administrador

Quité el rol a `lab.user01`.

![Aviso de rol retirado](img/ca-23-rol-retirado.png)

Con la directiva activada, pero sin el rol, el usuario volvió a entrar solo con la contraseña. La directiva se aplica por rol y no por usuario.

![Pantalla tras iniciar sesión sin rol](img/ca-24a-inicio-sesion-sin-mfa.png)

![Mis aplicaciones abierto sin rol](img/ca-24b-inicio-sesion-sin-mfa.png)

![Lista de registros de inicio de sesión sin rol](img/ca-25a-inicio-sesion-sin-rol.png)

![Detalle del registro, pestaña Acceso condicional, sin rol](img/ca-25b-inicio-sesion-sin-rol.png)

## Cómo comprobé que funciona

- What If indicó que la directiva se aplica a un usuario con rol de administrador y no a uno sin rol
- En modo solo informe, el usuario entró sin verificación en dos pasos y el registro anotó lo que habría pasado
- Con la directiva activada, le pidió el código de la aplicación de autenticación
- Al quitarle el rol, dejó de pedírselo

## Qué me falló o me costó entender

**Los valores predeterminados de seguridad bloquean el acceso condicional.** Estaban activados desde el principio, y hay que desactivarlos antes de crear una directiva.

**Los registros de inicio de sesión no aparecen al momento.** Tardaron unos 3 minutos en mostrar cada evento, así que al principio pensé que mi inicio de sesión no se había registrado.

**La hora de los registros.** Mi portal mostraba las fechas en UTC por defecto, que en España son una hora menos que la hora local, y por eso no me cuadraba la hora de mis pruebas con la de los eventos. Hay un botón arriba del listado para cambiarlo.

**El modo solo informe no bloquea nada.** Es fácil pensar que la directiva no funciona porque el usuario entra sin problema, pero el registro indica que se requería una acción del usuario. Sirve justo para ver el efecto antes de activarla.

**Un inicio de sesión a medias también queda registrado.** En una de las pruebas cerré la página sin introducir el código, y en los registros el intento aparece igualmente como interrumpido.

## Qué haría distinto en un entorno real

- Probaría siempre una directiva en modo solo informe, y revisaría los registros durante unos días antes de activarla.
- Tendría al menos dos cuentas de emergencia, excluidas de las directivas y con una llave de paso (FIDO2), porque Microsoft exige ahora la verificación en dos pasos incluso a estas cuentas al entrar en los portales de administración. Las probaría de vez en cuando.
- Incluiría todos los roles de administrador, y no solo los que usé en el laboratorio.

## Enlaces

- [Requerir MFA a administradores que acceden a los portales de Microsoft (Microsoft Learn)](https://learn.microsoft.com/en-ie/entra/identity/conditional-access/how-to-policy-mfa-admin-portals)
- [Cuentas de acceso de emergencia (Microsoft Learn)](https://learn.microsoft.com/en-za/Entra/Identity/role-based-access-control/security-emergency-access)
- [Detalles de la actividad de los registros de inicio de sesión (Microsoft Learn)](https://learn.microsoft.com/en-ca/entra/identity/monitoring-health/concept-sign-in-log-activity-details)
