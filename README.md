# Página web para proyectos

Portal privado donde se publican presentaciones y documentos de varios proyectos, en **https://mercuria-bo.site**.

Cada persona entra con su usuario y contraseña y solo ve los proyectos que tiene asignados. El contenido está **cifrado** (AES-GCM, con llaves derivadas de cada contraseña mediante PBKDF2): sin una contraseña válida, los archivos del repositorio son ilegibles, y en el repositorio no hay ninguna contraseña escrita.

## Proyectos actuales

| Proyecto | Tipo |
|---|---|
| TP2 · Estadígrafos de dispersión (Probabilidad y Estadística I, UPB) | Diapositivas |
| Minor in Data Analytics | Página web |

## Cómo se administra

Todo se hace desde la página, con la cuenta de administrador (**⚙ Administrar**):

- **Personas:** agregar o eliminar usuarios, cambiar contraseñas y marcar qué proyectos ve cada uno.
- **Proyectos:** subir un proyecto nuevo (PDF o página HTML autocontenida), editar su título y descripción, o eliminarlo.
- **Guardar:** sube los cambios a este repositorio con un *token* de GitHub (permiso *Contents: Read and write* solo sobre este repositorio). GitHub Pages los publica en 1–2 minutos.

## Estructura

```
index.html          Página completa: inicio de sesión, portal, visor y panel de administración
data/acceso.json    Usuarios, permisos y lista de proyectos (llaves cifradas, sin contraseñas)
data/p/*.enc        Contenido cifrado de cada proyecto
img/logo-upb.png    Logo
CNAME               Dominio personalizado (mercuria-bo.site)
```

No edites `data/acceso.json` ni los archivos `.enc` a mano: usa el panel de administración, que vuelve a cifrar todo correctamente.
