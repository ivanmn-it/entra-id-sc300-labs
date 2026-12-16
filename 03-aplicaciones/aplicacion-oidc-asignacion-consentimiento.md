# Aplicación registrada con OIDC: asignación por grupo y consentimiento de administrador

- **Área del SC-300:** Planificar e implementar identidades de carga de trabajo (aplicaciones)
- **Licencia usada:** Entra ID P2 (prueba activa); asignar grupos a una aplicación requiere al menos P1

## Qué quería conseguir

Registrar una aplicación en mi tenant que inicie sesión con OpenID Connect, restringir su acceso a un grupo con la asignación obligatoria, ver cómo funciona el consentimiento de administrador y comprobar qué pasa con un usuario que está fuera del grupo y qué cambia si se quita la asignación obligatoria.

## Requisitos previos

- Entra ID P1 o superior para asignar un grupo a la aplicación. Con Free solo se pueden asignar usuarios sueltos
- Una cuenta de administrador global, que registra la aplicación y concede el consentimiento
- Un grupo de seguridad con un solo miembro, `lab.user02`, y otro usuario de prueba, `lab.user03`, que queda fuera
- Una ventana de incógnito para iniciar sesión como los usuarios de prueba

Antes de este laboratorio intenté usar la aplicación de prueba SAML Toolkit de Microsoft, que no estaba disponible. Por eso usé una aplicación registrada en mi propio tenant.

## Pasos

### 1. Preparar el grupo

Usé el grupo de seguridad `GRP-Acceso-SAML`, que tiene como único miembro a `lab.user02`.

![Miembros del grupo](img/oidc-00.png)

### 2. Registrar la aplicación

Entra ID → Registros de aplicaciones → Nuevo registro. La llamé `APP-OIDC-Laboratorio`, para cuentas de solo mi directorio, y con una URI de redirección de tipo Web, `https://jwt.ms`, una web de Microsoft que muestra el contenido de un token.

![Formulario de registro de la aplicación](img/oidc-01a.png)

![Información general del registro](img/oidc-01b.png)

En Autenticación activé los tokens de id, que necesita este tipo de prueba, que usa el flujo implícito.

![Tokens de id activados](img/oidc-01c.png)

### 3. Asignar el grupo en la aplicación empresarial

Al registrar la aplicación, Entra crea también su aplicación empresarial, que es donde se controla quién puede entrar.

![Información general de la aplicación empresarial](img/oidc-02.png)

En Propiedades dejé la asignación requerida en Sí. Con eso, solo los usuarios asignados pueden iniciar sesión.

![Propiedades de la aplicación empresarial](img/oidc-03.png)

En Usuarios y grupos asigné el grupo.

![Selección del grupo para asignarlo](img/oidc-04a.png)

![Asignaciones de la aplicación](img/oidc-04b.png)

### 4. Primer inicio de sesión con lab.user02

Entré con `lab.user02` en una ventana de incógnito, con la dirección de inicio de sesión de la aplicación. Antes de dejarme pasar, Entra mostró una pantalla de que se necesita la aprobación de un administrador: el usuario no puede dar el consentimiento por sí mismo, y la aplicación necesita permiso para acceder a los recursos de la organización.

![Pantalla de aprobación del administrador](img/oidc-05a.png)

El consentimiento lo di yo, desde la aplicación empresarial, en Permisos, con el botón de conceder consentimiento de administrador.

![Permisos de la aplicación empresarial](img/oidc-05b.png)

Después del consentimiento, el inicio de sesión llegó a la dirección de redirección, `jwt.ms`, pero esa web respondió con un error 403 de aplicación web parada.

![Error 403 de la web de redirección](img/oidc-05c.png)

Como no funcionaba, cambié la URI de redirección en la autenticación de la aplicación a `https://jwt.io`, otra web que muestra el contenido de un token.

![URI de redirección cambiada](img/oidc-05d.png)

Con ese cambio, `lab.user02` entró y la web mostró su token.

![Token de lab.user02 en la web de prueba](img/oidc-05e.png)

### 5. Probar con lab.user03, que no está en el grupo

Con `lab.user03` el inicio de sesión se detuvo en una pantalla de error de Microsoft con el código AADSTS50105. El mensaje dice que el administrador configuró la aplicación para bloquear a los usuarios salvo que se les haya concedido acceso, y que `lab.user03` está bloqueado porque no es miembro directo de un grupo con acceso, ni tiene el acceso asignado directamente.

![Error AADSTS50105 de lab.user03](img/oidc-06.png)

### 6. Ver el rastro

En los registros de inicio de sesión aparecen los dos intentos.

![Registros de inicio de sesión](img/oidc-07a.png)

El de `lab.user02` figura como correcto.

![Detalle del inicio de sesión de lab.user02](img/oidc-07b.png)

El de `lab.user03` figura con error, con el código 50105 y el mismo motivo.

![Detalle del inicio de sesión de lab.user03](img/oidc-07c.png)

### 7. Quitar la asignación obligatoria

Para ver el contraste, cambié la asignación requerida a No.

![Asignación requerida en No](img/oidc-08.png)

Volví a entrar con `lab.user03`.

![Pantalla de inicio de sesión de lab.user03](img/oidc-09a.png)

Esta vez Entra lo dejó pasar y la web mostró su token.

![Token en la web de prueba](img/oidc-09b.png)

![Contenido del token de lab.user03](img/oidc-09c.png)

## Cómo comprobé que funciona

- `lab.user02`, que está en el grupo, inició sesión tras el consentimiento del administrador
- `lab.user03`, que no está en el grupo, fue bloqueado con el error AADSTS50105 mientras la asignación era obligatoria
- Al quitar la asignación obligatoria, `lab.user03` pudo entrar

## Qué me falló o me costó entender

**El usuario no podía consentir.** Entra pidió la aprobación de un administrador y no dejó que `lab.user02` diera el consentimiento por sí mismo. Se concede en la aplicación empresarial, en Permisos.

**La web de redirección estaba parada.** `jwt.ms` respondió con un 403 de aplicación web parada, y tuve que cambiar a `jwt.io`. Esta es una web de un tercero, así que solo es aceptable porque el token es de un usuario de pruebas.

**El mensaje del bloqueo es claro.** El error AADSTS50105 dice exactamente por qué se rechaza: el usuario no es miembro directo de un grupo con acceso ni tiene acceso asignado.

**La asignación obligatoria cambia el resultado.** Sin ella, un usuario que no estaba asignado entró igual. Es el ajuste que convierte la lista de asignados en un control de acceso real.

## Qué haría distinto en un entorno real

- Usaría el flujo de código de autorización y no el implícito, que es el que recomienda Microsoft para aplicaciones reales, y no enviaría tokens a webs de terceros.
- Al terminar la prueba, quitaría la URI de redirección de pruebas y el soporte de tokens de id. Yo dejé la aplicación como estaba al acabar, con la asignación requerida en No, y la volvería a poner en Sí.
- Asignaría la aplicación a grupos y no a usuarios sueltos, teniendo en cuenta que no se admiten grupos anidados y que la asignación de grupos requiere licencia P1.
- Configuraría un flujo para que los usuarios puedan pedir el consentimiento al administrador, en vez de depender de que alguien lo conceda a mano.

## Enlaces

- [Asignar usuarios y grupos a una aplicación (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
- [Administrar el acceso a una aplicación (Microsoft Learn)](https://learn.microsoft.com/entra/identity/enterprise-apps/what-is-access-management)
- [OpenID Connect en la plataforma de identidad de Microsoft (Microsoft Learn)](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc)
