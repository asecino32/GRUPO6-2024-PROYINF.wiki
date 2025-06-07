## HU7 (Plantillas)

### Problemas:

- No hay pruebas unitarias para las funcionalidades relacionadas a plantillas

- La lógica de sustitución de variables es frágil (usa reemplazos directos de strings)

- No hay validación del HTML ingresado en las plantillas

- Falta manejo de errores durante la generación de PDFs

### Trade-off:

- Implementar manejo de errores al crear un PDF

- Instaurar validación las plantillas HTML

### Riesgos asociados:

- Agregar código adicional

### Rationale:

- Mayor seguridad al validar el contenido HTML

- Sistema de plantillas más robusto usando el motor de Django

- Mejor experiencia de usuario con manejo adecuado de errores

## HU9 (Roles)

### Problemas:

- La autenticación de staff por nombre/apellido es poco segura y no sigue prácticas estándar

- Falta manejo de permisos más granular (todos los staff tienen los mismos permisos)

- Las pruebas no cubren todos los casos bordes (como usuarios inactivos)

### Trade-off:

- Cambiar el login de staff para usar email/contraseña en lugar de nombre/apellido

- Implementar grupos de Django para permisos más granulares

### Riesgos asociados:

- Tener que modificar el como funciona la base de datos para ajustarlo a lo que se busca

### Rationale:

- Mayor seguridad al seguir prácticas estándar de autenticación

- Más flexibilidad para asignar diferentes permisos

- Mejor organización del código con decoradores específicos
