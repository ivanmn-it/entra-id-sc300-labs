# Términos de uso con acceso condicional

- **Área del SC-300:** Planificar e implementar la gobernanza de identidades
- **Licencia usada:** Entra ID P2 (prueba activa); los términos de uso requieren al menos P1

## Qué quería conseguir

Subir un documento de términos de uso, crear una directiva de acceso condicional que se lo exija a un usuario de prueba, comprobar que le aparece al iniciar sesión y ver qué pasa cuando acepta y cuando rechaza.

## Requisitos previos

- Entra ID P1 o superior
- Un PDF con los términos. Hice uno de ejemplo de una página, con cinco normas de un entorno de laboratorio
- Un usuario de prueba, `lab.user02`, y otro, `lab.user03`, para el caso de rechazo
- El grupo `GRP-Emergencia`, para excluirlo de la directiva
- Una ventana de incógnito para iniciar sesión como los usuarios de prueba

## Pasos

### 1. Abrir los términos de uso

Entra ID → Acceso condicional → Términos de uso.

![Pantalla de términos de uso](img/tou-01.png)

### 2. Crear los términos

Los llamé `TdU-Laboratorio`, con el nombre para mostrar `Normas del laboratorio`, que es lo que ve el usuario. Subí el PDF y elegí el idioma español. Activé que los usuarios tengan que expandir el documento antes de aceptarlo, y dejé desactivados el consentimiento en cada dispositivo y la caducidad. Para aplicarlos elegí crear la directiva de acceso condicional más adelante.

![Formulario de nuevos términos de uso](img/tou-02.png)

![Términos creados en la lista](img/tou-03.png)

### 3. Crear la directiva de acceso condicional

Entra ID → Acceso condicional → Directivas → Nueva directiva, con el nombre `CA-TdU-Laboratorio`. En usuarios incluí solo a `lab.user02`.

![Usuario incluido en la directiva](img/tou-04a.png)

Excluí el grupo de emergencia.

![Grupo de emergencia excluido](img/tou-04b.png)

En recursos de destino elegí todos los recursos.

![Recursos de destino de la directiva](img/tou-05a.png)

Como control de concesión, exigir los términos de uso que acababa de crear.

![Control de concesión con los términos de uso](img/tou-05b.png)

La dejé activada.

![Estado de la directiva](img/tou-05c.png)

![Directiva creada en la lista](img/tou-06.png)

### 4. Probarlo como lab.user02

En una ventana de incógnito entré con `lab.user02` en `myapps.microsoft.com`. La directiva se aplicó al momento y no hubo que esperar: antes de dejarme pasar, Entra mostró la pantalla con los términos. En ningún momento me pidió la verificación en dos pasos, ni antes ni después de los términos, porque ninguna otra directiva se la exigía a ese usuario.

![Pantalla de condiciones de uso](img/tou-07a.png)

Como había activado la opción de expandir el documento, para aceptar hubo que abrir el PDF.

![Documento de términos expandido](img/tou-07b.png)

Tras aceptar, Mis aplicaciones se abrió con normalidad.

![Mis aplicaciones abierto](img/tou-07c.png)

### 5. Ver el rastro

La aceptación queda registrada en los registros de auditoría.

![Registros de auditoría](img/tou-08a.png)

En el registro de inicio de sesión, la pestaña de acceso condicional muestra el resultado de la directiva sobre ese acceso.

![Detalle del inicio de sesión](img/tou-08b.png)

### 6. Rechazar los términos

Añadí también a `lab.user03` a la directiva.

![Usuarios incluidos en la directiva](img/tou-09a.png)

En una ventana de incógnito entré con `lab.user03`, y le salió la pantalla de condiciones de uso.

![Condiciones de uso para lab.user03](img/tou-09b.png)

Al rechazarlas, Entra mostró una pantalla de acceso restringido y no pude entrar.

![Pantalla de acceso restringido](img/tou-09c.png)

El rechazo también queda anotado en los registros de auditoría.

![Registros de auditoría con el rechazo](img/tou-09d.png)

### 7. Limpiar

Al terminar, desactivé la directiva.

![Directiva desactivada](img/tou-10.png)

## Cómo comprobé que funciona

- Al iniciar sesión con la directiva activa, `lab.user02` vio los términos antes de acceder
- Después de aceptarlos, entró sin problema
- `lab.user03` rechazó los términos y se quedó sin acceso
- La aceptación y el rechazo constan en los registros

## Qué me falló o me costó entender

**No tardó nada en aplicarse.** La directiva funcionó al momento: no hubo que esperar a que se activara ni a que los registros se actualizaran, a diferencia de las revisiones de acceso, que tardaron horas en aplicar el resultado.

**Hay que exigir los términos desde una directiva.** Crear los términos de uso no basta para que se pidan: el usuario solo los ve cuando una directiva de acceso condicional los exige como control de concesión.

**Rechazar bloquea el acceso.** Aceptar es una condición para entrar, y quien no lo hace se queda fuera, aunque sus credenciales sean correctas.

## Qué haría distinto en un entorno real

- Aplicaría la directiva a todos los usuarios, con las cuentas de emergencia excluidas, después de probarla con un grupo piloto.
- Haría el documento más corto y con letra grande, para que se lea bien también en el móvil.
- Configuraría la caducidad del consentimiento, para que los usuarios vuelvan a aceptar los términos cada cierto tiempo o cuando cambie el documento.
- Tendría en cuenta que, según la documentación de Microsoft, los usuarios invitados de B2B no se admiten en los términos de uso, así que para ellos haría falta otra vía.
- Usaría los registros de auditoría como evidencia de quién aceptó los términos y cuándo.

## Enlaces

- [Términos de uso de Microsoft Entra con acceso condicional (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/terms-of-use)
- [Informe de aceptación de los términos de uso (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/plan-implement-entitlement-management/5-add-terms-of-use-acceptance-report)
