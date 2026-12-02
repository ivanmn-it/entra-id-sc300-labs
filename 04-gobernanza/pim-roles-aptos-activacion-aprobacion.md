# PIM: roles aptos, activación y aprobación

- **Área del SC-300:** Planificar e implementar la gobernanza de identidades
- **Licencia usada:** Entra ID P2 (prueba activa)

## Qué quería conseguir

Que `lab.user01` no tenga permisos de administrador de forma permanente: asignarle el rol como apto, activarlo por un tiempo limitado con justificación y verificación en dos pasos, y repetirlo exigiendo la aprobación de un administrador.

## Requisitos previos

- Entra ID P2, que es lo que permite asignar roles aptos
- `lab.user01` con licencia, y otro usuario, `lab.user02`, sobre el que probar el rol
- Una cuenta de administrador global que gestione la configuración y apruebe las solicitudes
- Una ventana de incógnito para iniciar sesión como `lab.user01` sin cerrar mi sesión de administrador

Solo toqué la configuración del rol de Administrador del departamento de soporte técnico. No modifiqué el rol de Administrador global ni convertí mi cuenta en apta.

## Pasos

### 1. Abrir PIM

Gobierno de ID → Privileged Identity Management → Roles de Microsoft Entra.

![Panel de Privileged Identity Management](img/pim-01.png)

### 2. Configurar el rol

Abrí el rol del departamento de soporte técnico y su configuración. Estos son los valores que traía por defecto: la activación puede durar hasta 8 horas, no pide nada especial al activar, pide justificación, no requiere aprobación, y admite asignaciones aptas y activas permanentes.

![Configuración del rol antes de editarla](img/pim-02.png)

La edité: bajé la duración máxima de la activación a 1 hora, exigí Azure MFA en la activación y dejé marcada la justificación.

![Pestaña de activación editada](img/pim-03.png)

![Aviso de configuración actualizada](img/pim-04.png)

### 3. Dejar a lab.user01 como apto

En el rol, Agregar asignaciones. Elegí a `lab.user01` y el tipo de asignación apta.

![Selección del usuario y del rol](img/pim-05.png)

![Tipo de asignación y duración](img/pim-06.png)

![Aviso de rol asignado](img/pim-07a.png)

En la lista de asignaciones, `lab.user01` aparece como apto, y no figura entre las activas.

![Asignaciones aptas](img/pim-07b.png)

![Asignaciones activas](img/pim-07c.png)

### 4. Probar como lab.user01

En una ventana de incógnito entré con `lab.user01`. Me pidió un código de la aplicación de autenticación.

![Solicitud del código](img/pim-08.png)

Antes de activar nada, intenté restablecer la contraseña de `lab.user02` y no me dejó: no tenía los privilegios necesarios.

![Error al restablecer la contraseña sin el rol activo](img/pim-09.png)

En PIM, Mis roles, el rol aparece como apto.

![Roles aptos](img/pim-10.png)

Lo activé, indicando la duración y una justificación.

![Panel de activación](img/pim-11.png)

![Solicitud en validación](img/pim-12.png)

![El rol aparece como activo](img/pim-13.png)

Con el rol activo, ya pude restablecer la contraseña de `lab.user02`.

![Restablecer la contraseña con el rol activo](img/pim-14.png)

### 5. Desactivar el rol

Desactivé el rol a mano.

![Panel de desactivación](img/pim-15.png)

Me dio un error: el rol lleva activo demasiado poco tiempo y el mínimo es de 5 minutos. Esperé esos 5 minutos y lo repetí.

![Error al desactivar antes de tiempo](img/pim-16.png)

![Rol desactivado correctamente](img/pim-17.png)

### 6. Ver el rastro

![Panel de roles tras desactivar](img/pim-18.png)

![Registros de auditoría](img/pim-19.png)

### 7. Repetirlo con aprobación

Volví a la configuración del rol y marqué que se requiere aprobación para activar, con mi cuenta de administrador como aprobadora.

![Configuración con aprobación](img/pim-20.png)

![Aviso de configuración actualizada](img/pim-21.png)

Como `lab.user01`, solicité la activación. En esta ocasión el rol no se activa solo: la solicitud queda a la espera de que alguien la apruebe.

![Aviso de solicitud de activación enviada](img/pim-22.png)

Como administrador, abrí la solicitud pendiente en Aprobar solicitudes.

![Solicitudes pendientes](img/pim-23.png)

La aprobé con una justificación.

![Aprobar la solicitud](img/pim-24.png)

![Aviso de solicitud aprobada](img/pim-25.png)

Tras la aprobación, `lab.user01` ya tenía el rol activo.

![Rol activo tras la aprobación](img/pim-26.png)

### 8. Limpiar

Al terminar, quité la asignación de `lab.user01` para dejar el rol sin usuarios. Para poder hacerlo, tuve que desactivar antes el rol activo y volví a topar con la espera de 5 minutos.

![Asignación eliminada](img/pim-27.png)

## Cómo comprobé que funciona

- Sin el rol activo, `lab.user01` no pudo restablecer la contraseña de otro usuario
- Con el rol activado, sí pudo
- Con la aprobación exigida, el rol no se activó hasta que lo aprobé yo
- El rastro de las activaciones quedó en los registros de auditoría

## Qué me falló o me costó entender

**Un rol activado no se puede desactivar antes de 5 minutos.** Al intentarlo salió un error que dice que la duración activa es demasiado corta y que el mínimo requerido es de 5 minutos. Tuve que esperar, y me pasó dos veces: al desactivar el rol después de la primera prueba, y otra vez al limpiar tras la aprobación.

**Algunos textos de PIM aparecen sin traducir.** Ese error me salió en inglés, y también hay opciones en inglés en la configuración del rol.

**En PIM, la verificación en dos pasos se llama "Azure MFA".** Es la opción que hay que elegir para exigir verificación al activar un rol.

## Qué haría distinto en un entorno real

- Daría los roles de administrador como aptos y no como permanentes, y reservaría la asignación permanente para la cuenta de emergencia.
- Exigiría aprobación en los roles más sensibles, como el de Administrador global, y pondría a más de un aprobador.
- Pondría una duración de activación corta y pediría justificación, para que cada uso de un rol quede explicado.
- Tendría presente que PIM controla la activación, pero no puede exigir verificación en dos pasos una vez que el rol ya está activo.
- Revisaría el historial de activaciones con cierta frecuencia.

## Enlaces

- [Configurar los ajustes de los roles de Microsoft Entra en Privileged Identity Management (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Configurar Privileged Identity Management (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/examine-privileged-identity-management/3-configure-privileged-identity-management)
