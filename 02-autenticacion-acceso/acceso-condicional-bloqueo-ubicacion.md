# Acceso condicional: bloqueo por ubicación

- **Área del SC-300:** Implementar y administrar la autenticación y el acceso
- **Licencia usada:** Entra ID P2 (prueba activa)

## Qué quería conseguir

Bloquear el acceso de un usuario de prueba desde cualquier sitio que no sea España, con una ubicación con nombre y una directiva de acceso condicional. La probé primero en modo solo informe, después activada, y comprobé que el acceso se restablece al volver a la normalidad.

## Requisitos previos

- Un usuario de prueba, `lab.user02`, sin rol de administrador
- El grupo `GRP-Emergencia` con la cuenta de emergencia, para excluirlo de la directiva
- Una ventana de incógnito para iniciar sesión como `lab.user02` sin cerrar mi sesión de administrador

Esta directiva se dirige solo a `lab.user02` y no a los administradores. Una directiva de bloqueo mal configurada puede dejarme fuera de mi propio tenant, y así lo evito.

## Pasos

### 1. Crear la ubicación con nombre

Entra ID → Acceso condicional → Ubicaciones con nombre. Creé una ubicación por países, `Países de operación`, determinada por dirección IP, con solo España marcada.

![Ubicaciones con nombre](img/ubi-00-ubicaciones-nombre.png)

![Formulario de la nueva ubicación](img/ubi-01-nueva-ubicacion.png)

![Ubicación creada](img/ubi-02-ubicacion-creada.png)

### 2. Crear la directiva

Entra ID → Acceso condicional → Directivas → Nueva directiva. La llamé `CA-Bloqueo-fuera-de-España`.

En usuarios incluí solo a `lab.user02`.

![Lista de usuarios para elegir](img/ubi-03a-usuarios.png)

![Usuario incluido en la directiva](img/ubi-03b-usuarios.png)

Excluí el grupo de la cuenta de emergencia.

![Grupo de emergencia excluido](img/ubi-04-excluir-grupo.png)

En recursos de destino, todos los recursos. En la condición de ubicaciones, incluí cualquier ubicación y excluí `Países de operación`, de modo que la directiva se aplica a todo lo que no sea España.

![Ubicaciones incluidas](img/ubi-05-ubicacion-incluir.png)

![Ubicación excluida](img/ubi-06-ubicacion-excluir.png)

Como control de acceso, bloquear el acceso, y la dejé en modo solo informe.

![Bloquear el acceso](img/ubi-07-bloquear.png)

![Directiva creada](img/ubi-08-directiva-creada.png)

### 3. Comprobarla con What If

Con `lab.user02` y una dirección IP de Estados Unidos, la directiva se aplicaría.

![What If con una IP de otro país](img/ubi-09-what-if-otra-ip.png)

Con mi IP, que es de España, no se aplica.

![What If con mi IP](img/ubi-10-what-if-tu-ip.png)

### 4. Probar desde España

Con la directiva en modo solo informe, entré con `lab.user02` en `myapps.microsoft.com` desde mi ubicación habitual, y funcionó sin problema.

![Pantalla de mantener la sesión iniciada](img/ubi-11a-inicio-sesion-espana.png)

![Mis aplicaciones abierto](img/ubi-11b-inicio-sesion-espana.png)

En los registros de inicio de sesión, la pestaña Acceso condicional indica que la directiva no se aplicó.

![Lista de registros de inicio de sesión](img/ubi-12a-registro-no-aplicada.png)

![Detalle del registro, pestaña Acceso condicional](img/ubi-12b-registro-no-aplicada.png)

### 5. Simular que estoy en otro país

Para ver el bloqueo sin salir de España, cambié la ubicación permitida: quité España y puse Francia, con lo que mi IP quedó fuera de ella.

![Edición de la ubicación](img/ubi-13a-ubicacion-modificada.png)

![Aviso de ubicación actualizada](img/ubi-13b-ubicacion-modificada.png)

Con la directiva todavía en modo solo informe, `lab.user02` entró sin problema.

![Mis aplicaciones abierto en modo solo informe](img/ubi-14-sesion-iniciada-myapps.png)

Pero el registro anota lo que habría pasado con la directiva activada.

![Lista de registros en modo solo informe](img/ubi-15a-registro-solo-informe-bloqueo.png)

![Detalle del registro en modo solo informe](img/ubi-15b-registro-solo-informe-bloqueo.png)

Después activé la directiva.

![Aviso de directiva actualizada](img/ubi-16-directiva-activada.png)

Con ella activa, `lab.user02` inició sesión, pero no pudo acceder a la aplicación. Entra mostró este mensaje:

> No puede acceder a este recurso. Ha iniciado sesión correctamente, pero no cumple los criterios para poder acceder a este recurso. Puede que haya iniciado sesión en un navegador, una aplicación o una ubicación restringidos por su administrador.

![Pantalla de acceso bloqueado](img/ubi-17-acceso-bloqueado.png)

El bloqueo queda registrado.

![Lista de registros con el bloqueo](img/ubi-18a-registro-bloqueado.png)

![Detalle del registro con el bloqueo](img/ubi-18b-registro-bloqueado.png)

### 6. Volver a la normalidad

Restauré España en la ubicación y devolví la directiva al modo solo informe.

![Ubicación restaurada](img/ubi-19-ubicacion-restaurada.png)

![Directiva en solo informe](img/ubi-20-directiva-solo-informe.png)

Con eso, `lab.user02` volvió a entrar sin problema.

![Pantalla de mantener la sesión iniciada](img/ubi-21a-acceso-restaurado.png)

![Mis aplicaciones abierto](img/ubi-21b-acceso-restaurado.png)

## Cómo comprobé que funciona

- What If indicó que la directiva se aplica con una IP de otro país y no con la mía
- Desde España, el usuario entró y el registro marcó la directiva como no aplicada
- Con España fuera de la ubicación permitida y la directiva activada, el acceso quedó bloqueado
- Al restaurar la ubicación y la directiva, el acceso volvió

## Qué me falló o me costó entender

**El acceso condicional aparece en dos sitios del menú.** Hay una entrada en Entra ID y otra en ID Protection, llamada "Acceso condicional basado en riesgos". Las dos llevan al mismo sitio, con el mismo menú lateral. La primera abre el resumen y la segunda, la lista de directivas.

**Marqué mal los recursos de destino.** Al crear la directiva dejé seleccionada la opción "All agent resources" en vez de "Todos los recursos" (antes "Todas las aplicaciones en la nube"). Los nombres se parecen, y la primera aparece sin traducir. What If me avisó: la directiva salía entre las que no se aplicarían, con "Aplicaciones en la nube" como motivo. Es una ventaja de esta herramienta: no solo dice si una directiva se aplica, también por qué no.

**El bloqueo no se parece a un error de contraseña.** El usuario inicia sesión correctamente, y es después cuando le dicen que no puede acceder al recurso.

## Qué haría distinto en un entorno real

- Combinaría el bloqueo por país con otras directivas, como la verificación en dos pasos. La ubicación se determina por la dirección IP, y con una VPN o un proxy la IP que evalúa Entra es la del proxy, así que se puede esquivar. Es una capa más y no una defensa completa.
- Probaría siempre la directiva en modo solo informe antes de activarla, y excluiría las cuentas de emergencia.
- Revisaría en la información general del acceso condicional cuántos usuarios han iniciado sesión sin ninguna directiva que los cubra.

## Enlaces

- [Acceso condicional: bloquear el acceso por ubicación (Microsoft Learn)](https://learn.microsoft.com/entra/identity/conditional-access/policy-block-by-location)
- [La condición de ubicación en el acceso condicional (Microsoft Learn)](https://learn.microsoft.com/entra/identity/conditional-access/location-condition)
