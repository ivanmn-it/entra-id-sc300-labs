# Revisiones de acceso a grupos

- **Área del SC-300:** Planificar e implementar la gobernanza de identidades
- **Licencia usada:** Entra ID P2 (prueba activa)

## Qué quería conseguir

Lanzar una revisión de acceso sobre un grupo, con mi cuenta de administrador como revisora, aprobar a dos usuarios y denegar a uno, y comprobar que al aplicar el resultado el usuario denegado deja de ser miembro del grupo.

## Requisitos previos

- Entra ID P2
- Una cuenta de administrador global, para crear la revisión y revisarla
- Un grupo de seguridad de pertenencia asignada con tres usuarios de prueba

Con la aplicación automática de resultados activada y la opción de retirar el acceso si los revisores no responden, una revisión que nadie contesta podría quitar todo el acceso al grupo. Por eso dejé la aplicación manual y la revisión solo sobre este grupo de prueba.

## Pasos

### 1. Preparar el grupo

Creé un grupo de seguridad, `GRP-Revision-Acceso`, de pertenencia asignada, con `lab.user01`, `lab.user02` y `lab.user03`.

![Nuevo grupo y selección de miembros](img/rev-01a.png)

![Grupo con sus tres miembros](img/rev-01b.png)

### 2. Abrir las revisiones de acceso

Gobierno de ID → Revisiones de acceso.

![Pantalla de revisiones de acceso](img/rev-02.png)

### 3. Crear la revisión

Al pulsar Nueva revisión de acceso, el portal pide primero elegir una plantilla. Elegí Resource review, que sirve para revisar el acceso a un grupo, un equipo, una aplicación, un paquete de acceso o un rol. Esta pantalla me salió sin traducir.

![Elegir plantilla de revisión](img/rev-03.png)

En el tipo de revisión elegí equipos y grupos, con todos los usuarios, y seleccioné `GRP-Revision-Acceso`.

![Tipo de revisión y grupo elegido](img/rev-04.png)

Como revisores, usuarios seleccionados: mi cuenta de administrador.

![Selección de revisores](img/rev-05.png)

La programé una sola vez, con una duración de 1 día, empezando el mismo día.

![Duración y periodicidad](img/rev-06.png)

En las opciones de finalización dejé desactivada la aplicación automática de resultados, y "si los revisores no responden" en sin cambios.

![Configuración al finalizar](img/rev-07.png)

La llamé `Revision-GRP-Revision-Acceso` y la creé.

![Revisión y creación](img/rev-08.png)

![Aviso de revisión creada](img/rev-09a.png)

![La revisión en la lista](img/rev-09b.png)

### 4. Hacer la revisión como revisor

Como revisor, entré en la página de revisiones de acceso de mi cuenta, donde aparece la revisión pendiente.

![Revisión pendiente](img/rev-10.png)

Allí se ven los tres usuarios del grupo, con las opciones de aprobar y denegar.

![Lista de usuarios a revisar](img/rev-11.png)

Aprobé a `lab.user01` y a `lab.user02`, indicando un motivo en cada decisión.

![Aprobar el acceso de lab.user01](img/rev-11a.png)

![Aprobar el acceso de lab.user02](img/rev-11b.png)

Denegué a `lab.user03`, también con un motivo.

![Denegar el acceso de lab.user03](img/rev-11c.png)

El portal avisa de que las decisiones se están procesando y que los cambios pueden tardar en aparecer. Ese aviso me salió en inglés.

![Aviso de decisión enviada](img/rev-11d.png)

![Estado de la revisión en la lista](img/rev-12.png)

### 5. Ver los resultados y detener la revisión

En los resultados constan las tres decisiones: dos aprobadas y una denegada.

![Resultados de la revisión](img/rev-13a.png)

![Información general con el progreso](img/rev-13b.png)

Como la revisión duraba un día y quería ver el resultado sin esperar, la detuve a mano.

![Aviso de solicitud para detener la revisión](img/rev-13c.png)

![Información general tras detener la revisión, captura 1](img/rev-13d.png)

![Información general tras detener la revisión, captura 2](img/rev-13e.png)

![Información general tras detener la revisión, captura 3](img/rev-13f.png)

### 6. La retirada tardó horas

Según la documentación de Microsoft, al aplicar los resultados se espera ver a los usuarios denegados retirados del grupo en unos pocos minutos. En mi caso no fue así.

Después de detener la revisión, el estado pasó a Aplicando y no cambió durante toda la tarde y la noche. Los botones de la revisión quedaron bloqueados y `lab.user03` seguía en el grupo.

El registro de auditoría cuenta la secuencia, con mis horas locales:

- **4/12, 18:45:** la revisión termina, porque la detuve a mano
- **5/12, 00:02:** aparece "Apply decision", con mi usuario como actor
- **5/12, 00:05:** aparece "Apply review", ejecutado por Identity Governance, que es cuando `lab.user03` sale del grupo

Entre detener la revisión y la retirada pasaron unas 5 horas y 20 minutos. Entre la acción de aplicar y la retirada, unos 3 minutos. Yo solo lo comprobé a la mañana siguiente y ya estaba hecho.

![Registro de auditoría de la revisión](img/rev-14a.png)

![Registro de auditoría general](img/rev-14b.png)

![Registro con las acciones de aplicar resaltadas](img/rev-18.png)

### 7. Comprobar el resultado

`lab.user03` ya no figura entre los miembros del grupo.

![Miembros del grupo tras la revisión](img/rev-15.png)

La revisión figura con el resultado aplicado.

![Estado final de la revisión](img/rev-16.png)

En los resultados aparecen ya quién y cuándo aplicó el resultado.

![Resultados con la fecha de aplicación](img/rev-17.png)

![Lista de revisiones al final](img/rev-19.png)

## Cómo comprobé que funciona

- Las tres decisiones quedaron registradas: dos aprobadas y una denegada
- Al aplicarse el resultado, el usuario denegado salió del grupo, y los dos aprobados se quedaron
- El registro de auditoría recoge la creación, las decisiones, el fin de la revisión y la aplicación del resultado

## Qué me falló o me costó entender

**La aplicación del resultado tardó horas.** La documentación habla de unos pocos minutos. En mi caso, desde que detuve la revisión hasta que el usuario salió del grupo pasaron unas 5 horas y 20 minutos, y durante todo ese tiempo el estado fue Aplicando. No sé a qué se debió, pero me enseñó a no dar por hecho que una decisión de acceso tiene efecto al instante.

**Con la revisión en Aplicando no se puede hacer nada.** Todos los botones de la revisión (eliminar, detener, restablecer y aplicar) estaban bloqueados, así que no podía cancelarla ni repetir la aplicación.

**Hay textos sin traducir.** La pantalla de plantillas y el aviso de las decisiones enviadas salieron en inglés.

**Aprobar o denegar no cambia nada por sí solo.** Con la aplicación automática desactivada, las decisiones solo quedan registradas, y hay que detener la revisión y aplicar los resultados para que se retire el acceso.

## Qué haría distinto en un entorno real

- Después de aplicar un resultado, comprobaría la pertenencia al grupo y el registro de auditoría, en vez de fiarme del estado de la revisión.
- Para accesos sensibles, no dependería de que la retirada sea inmediata: durante las horas que pueda tardar, el usuario sigue teniendo acceso.
- Haría que los propietarios del grupo, que conocen a sus miembros, fueran los revisores, en lugar de un administrador global.
- Programaría revisiones periódicas, no solo una, y probaría la aplicación automática en un grupo pequeño antes de usarla en uno importante.

## Enlaces

- [Qué son las revisiones de acceso (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
- [Completar una revisión de acceso de grupos y aplicaciones (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/id-governance/complete-access-review)
