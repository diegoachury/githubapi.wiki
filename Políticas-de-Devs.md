## Objetivo
Este documento establece los estándares de nomenclatura para todos los proyectos de desarrollo de software dentro de la compañía, asegurando un enfoque consistente y estandarizado que facilita la colaboración y el mantenimiento del código.

## 1. Bases de Datos
- **Nombres de Tablas**: Usar sustantivos en plural y en minúsculas. Ejemplo: `usuarios`, `productos`.
- **Nombres de Columnas**: Usar minúsculas y separar palabras con guiones bajos. Ejemplo: `fecha_creacion`, `nombre_usuario`.
- **Claves Primarias**: Nombrar simplemente como `id`.
- **Claves Extranjeras**: Usar el formato `<nombre_tabla_singular>_id`. Ejemplo: `usuario_id`, `producto_id`.
- **Índices**: Prefijar con `idx_` seguido de los nombres de las columnas implicadas. Ejemplo: `idx_nombreApellido`.

## 2. Variables y Constantes
- **Variables**: Usar camelCase y nombres descriptivos. Ejemplo: `conteoUsuarios`, `tablaPrecios`.
- **Constantes**: Usar mayúsculas con palabras separadas por guiones bajos. Ejemplo: `MAX_USUARIOS`, `COLOR_PRIMARIO`.
- **Variables Temporales o de Índice en Bucles**: Usar nombres cortos como `i`, `j`, `k` para índices.

## 3. Funciones y Métodos
- **Funciones**: Usar camelCase y nombres que reflejen claramente la acción y el objeto involucrado. Ejemplo: `calcularTotal`, `obtenerDatosUsuario`.
- **Funciones Booleanas**: Comenzar con `es`, `tiene` o verbos similares. Ejemplo: `esValido`, `tieneAcceso`.
- **Parámetros**: Usar nombres descriptivos en camelCase. Ejemplo: `precioInicial`, `cantidadProducto`.

## 4. Clases
- **Clases**: Usar PascalCase. El nombre debe reflejar claramente su responsabilidad. Ejemplo: `GestorArchivos`, `Usuario`.
- **Métodos de Clase**: Seguir las mismas reglas que para funciones.
- **Propiedades de Clase**: Usar camelCase y ser descriptivas. Ejemplo: `cuentaActiva`, `listaAmigos`.

## 5. Repositorios Git
- **Nombres de Repositorios**: Usar nombres cortos y descriptivos en minúsculas, separados por guiones si es necesario. Ejemplo: `gestor-documentos`, `api-usuarios`.
- **Ramas**:
  - **Principal**: Llamar `main` o `master`.
  - **Desarrollo**: Usar `develop` o `dev`.
  - **Características**: Prefijar con `feature/` seguido por una descripción breve. Ejemplo: `feature/loginSocial`.
  - **Correcciones**: Prefijar con `fix/` seguido por el identificador del problema o una descripción corta. Ejemplo: `fix/42-cargaLenta`.
- **Commits**: Comenzar con un verbo en infinitivo, seguido de una descripción clara del cambio. Ejemplo: "Agregar validación de correo electrónico".

## 6. Documentación
- **Código**: Comentar usando un estilo consistente, preferiblemente JSDoc para JavaScript. Los comentarios deben explicar el "por qué" detrás del código, no el "qué".
- **README.md**: Incluir objetivos del proyecto, cómo ejecutarlo, dependencias y contactos de los desarrolladores.
