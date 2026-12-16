# Laboratorios de Microsoft Entra ID (SC-300)

Repositorio donde voy documentando las prácticas que hago en mi propio tenant de laboratorio mientras repaso y amplío lo que aprendí para la certificación **SC-300 (Microsoft Identity and Access Administrator)**, que aprobé en Julio de 2026.

Trabajo en soporte desde backoffice y quiero dar el salto a un puesto de administración de identidades en remoto. Aquí dejo lo que voy haciendo, con sus pasos, sus capturas y también lo que me ha fallado por el camino.

## Cómo está organizado

| Carpeta | Contenido |
|---|---|
| [`01-identidades`](01-identidades/) | Usuarios, grupos, licencias, invitados B2B, roles y privilegios |
| [`02-autenticacion-acceso`](02-autenticacion-acceso/) | MFA, SSPR, Acceso condicional, Identity Protection |
| [`03-aplicaciones`](03-aplicaciones/) | Registro de apps, aplicaciones empresariales, SSO, consentimiento |
| [`04-gobernanza`](04-gobernanza/) | PIM, revisiones de acceso, gestión de derechos, términos de uso |
| [`plantillas`](plantillas/) | Plantilla que uso para cada laboratorio |

Cada laboratorio es un archivo `.md` dentro de su carpeta. Los índices de cada carpeta indican cuáles tengo hechos.

## Entorno

- Tenant de laboratorio en Azure (cuenta gratuita)
- Licencia Entra ID P2 de prueba (algunos laboratorios dependen de ella y los marco)
- PowerShell 7 con el módulo `Microsoft.Graph`
- Todo lo que se ve en las capturas es de un tenant de pruebas. No hay datos reales

## Laboratorios hechos

Voy marcando aquí a medida que los termino.

- [x] [Usuarios, grupos y licencias por grupo](01-identidades/usuarios-grupos-licencias.md)
- [x] [Grupos dinámicos por departamento](01-identidades/grupos-dinamicos.md)
- [x] [Identidades externas (B2B)](01-identidades/identidades-externas-b2b.md)
- [x] [Roles de administrador y mínimo privilegio](01-identidades/roles-administrador.md)
- [x] [Restablecimiento de contraseña de autoservicio (SSPR)](02-autenticacion-acceso/sspr-restablecimiento-contrasena.md)
- [x] [Acceso condicional: MFA para administradores](acceso-condicional-mfa-administradores.md)
- [x] [Acceso condicional: bloqueo por ubicación](acceso-condicional-bloqueo-ubicacion.md)
- [x] [PIM: roles con activación temporal y aprobación](pim-roles-aptos-activacion-aprobacion.md)
- [x] [Identity Protection: políticas de riesgo](identity-protection-riesgo.md)
- [x] [Revisiones de acceso a grupos](revisiones-acceso.md)
- [x] [Gestión de derechos: paquetes de acceso](gestion-derechos-paquete-acceso.md)
- [x] [Términos de uso](terminos-de-uso.md) 
- [x] [Aplicación registrada con OIDC: asignación por grupo y consentimiento de administrador](aplicacion-oidc-asignacion-consentimiento.md) 
## Contacto

- LinkedIn: [Mi perfil](https://www.linkedin.com/in/ivanmn)
- Certificación: [Microsoft Certified: Identity and Access Administrator Associate (SC-300)](https://learn.microsoft.com/es-es/users/ivanmoraisnez-7305/credentials/2b4ca728888dc50a)
