# Gestión de derechos: paquetes de acceso

- **Área del SC-300:** Planificar e implementar la gobernanza de identidades
- **Licencia usada:** Entra ID P2 (prueba activa)

## Qué quería conseguir

Crear un paquete de acceso que da pertenencia a un grupo, definir quién puede pedirlo y quién lo aprueba, hacer que un usuario lo solicite, aprobarlo y comprobar que entra en el grupo. Después, retirar la asignación y comprobar que sale.

## Requisitos previos

- Entra ID P2 o ID Governance
- Una cuenta de administrador global, que crea el paquete y actúa como aprobadora
- Un usuario de prueba, `lab.user02`, que solicita el paquete
- Un grupo de seguridad vacío, que es el recurso del paquete

## Pasos

### 1. Preparar el grupo

Creé un grupo de seguridad, `GRP-Derechos-Proyecto`, de pertenencia asignada y sin ningún miembro, para ver con claridad quién entra a través del paquete.

![Nuevo grupo de seguridad](img/ent-00.png)

![Grupo vacío](img/ent-01.png)

### 2. Abrir la gestión de derechos

Gobierno de ID, en la parte de administración de derechos.

![Introducción a Identity Governance](img/ent-02.png)

### 3. Crear el paquete de acceso

Nuevo paquete de acceso. En la pestaña básica lo llamé `PA-Proyecto-Laboratorio` y dejé el catálogo General.

![Pestaña básica del paquete](img/ent-03.png)

En los roles de recursos, el grupo no aparece por defecto, porque no está en el catálogo General. Hay que marcar la casilla que permite ver los grupos de seguridad que están fuera del catálogo, señalada con la flecha roja.

![Casilla para incluir grupos que no están en el catálogo](img/ent-04a.png)

Con eso apareció `GRP-Derechos-Proyecto`, y lo seleccioné.

![Grupo seleccionado](img/ent-04b.png)

Elegí el rol de miembro del grupo.

![Rol del recurso en el paquete](img/ent-04c.png)

### 4. Definir la directiva de solicitud

En la pestaña de solicitudes elegí quién puede conseguir el paquete: usuarios de mi directorio, solo `lab.user02`, y que lo pida para sí mismo. Debajo aparece un aviso morado: dice que las solicitudes en nombre de otra persona requieren una suscripción de Entra ID Governance. No usé esa función.

![Quién puede solicitar el paquete](img/ent-05a.png)

Exigí aprobación, con mi cuenta de administrador como aprobadora, y justificación del solicitante.

![Configuración de la aprobación](img/ent-05b.png)

En el ciclo de vida configuré la caducidad del acceso.

![Ciclo de vida](img/ent-06.png)

Revisé el resumen y lo creé.

![Resumen del paquete](img/ent-07a.png)

![Resumen del paquete, final](img/ent-07b.png)

![Paquete de acceso creado](img/ent-08.png)

### 5. Solicitar el paquete como lab.user02

En una ventana de incógnito, `lab.user02` entró en el portal Mi acceso.

![Mi acceso](img/ent-09.png)

El paquete aparece entre los disponibles.

![Paquetes de acceso disponibles](img/ent-10a.png)

Lo solicitó para sí mismo.

![Detalles de la solicitud](img/ent-10b.png)

El formulario pide una justificación comercial.

![Preguntas adicionales con la justificación](img/ent-10c.png)

El aviso confirma que la solicitud se está procesando. Marca las 23:07 en hora GMT, que son las 00:07 en mi hora local.

![Aviso de solicitud en proceso](img/ent-10d.png)

### 6. Aprobar la solicitud

Desde el portal de administración, en el paquete, la solicitud de `Lab User 02` aparece como pendiente de aprobación. Esa pantalla solo muestra el estado, y no tiene ningún botón para aprobar.

![Solicitud pendiente de aprobación](img/ent-12.png)

La aprobación se hace en Mi acceso, en el apartado de aprobaciones, con la cuenta de administrador.

![Aprobaciones pendientes en Mi acceso](img/ent-11a.png)

Abrí la solicitud, elegí aprobar y escribí un motivo.

![Panel de aprobación](img/ent-11b.png)

![Aviso de usuario aprobado](img/ent-11c.png)

### 7. Comprobar el resultado

En el paquete, la asignación de `lab.user02` ya figura.

![Asignaciones del paquete](img/ent-13.png)

Y `lab.user02` ya es miembro del grupo. Entró al instante, nada más aprobar.

![Miembros del grupo](img/ent-14.png)

### 8. Retirar la asignación

Quité la asignación de `lab.user02` del paquete.

![Quitar la asignación](img/ent-15a.png)

![Asignaciones sin lab.user02](img/ent-15b.png)

El usuario salió del grupo también al instante.

![Grupo otra vez sin miembros](img/ent-15c.png)

## Cómo comprobé que funciona

- Sin aprobación, la solicitud quedó pendiente
- Tras aprobarla, la asignación apareció y `lab.user02` entró en el grupo
- Al quitar la asignación, `lab.user02` salió del grupo

## Qué me falló o me costó entender

**El grupo no aparecía al crear el paquete.** Los grupos que no están en el catálogo General no se muestran por defecto. Hay que marcar la casilla que incluye los grupos de seguridad fuera del catálogo.

**Las solicitudes no se aprueban desde el portal de administración.** La pantalla de solicitudes del paquete solo enseña el estado. El aprobador tiene que entrar en Mi acceso y abrir el apartado de aprobaciones.

**Los avisos muestran la hora en GMT.** Los avisos de la solicitud y de la aprobación llevan la hora GMT, y en España hay una hora de diferencia.

**Las pantallas mezclan idiomas.** El portal de administración del paquete salió en inglés y Mi acceso, en español.

**El efecto fue inmediato, a diferencia de la revisión de acceso.** El usuario entró y salió del grupo al instante, mientras que en la revisión de acceso la retirada tardó más de cinco horas.

## Qué haría distinto en un entorno real

- Usaría aprobadores distintos del solicitante, y más de uno, o la aprobación del responsable del usuario.
- Pondría caducidad a los accesos y una revisión de acceso sobre el paquete, para que el acceso no dure indefinidamente.
- Agruparía en un paquete todo lo que necesita un proyecto, en lugar de dar altas sueltas a cada recurso, y usaría catálogos propios y no el General.

## Enlaces

- [Tutorial: gestionar el acceso a recursos con la gestión de derechos (Microsoft Learn)](https://learn.microsoft.com/en-gb/entra/id-governance/entitlement-management-access-package-first)
- [Aprobar o denegar solicitudes de acceso en la gestión de derechos (Microsoft Learn)](https://learn.microsoft.com/en-gb/entra/id-governance/entitlement-management-request-approve)
- [Crear un paquete de acceso en la gestión de derechos (Microsoft Learn)](https://learn.microsoft.com/entra/id-governance/entitlement-management-access-package-create)
