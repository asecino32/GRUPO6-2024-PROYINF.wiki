HU7 (Plantillas)

- Cambios propuestos:
Permitir guardar plantillas personalizadas (CA3: Dado un usuario, podrá guardar su diseño como plantilla reusable).
Optimizar carga de plantillas con caché (mejora rendimiento).

HU9 (Roles)

- Cambios propuestos:
Añadir permisos granulares (ej: "editor" puede borrar boletines pero no gestionar usuarios).
Implementar SSO (Single Sign-On) para interoperabilidad con otros sistemas (ej: Google Workspace).

### Trade-offs y Riesgos Identificados

| **Historia de Usuario** | **Trade-off**                                  | **Riesgo Asociado**                          |
|-------------------------|-----------------------------------------------|---------------------------------------------|
| **HU6** (Comentarios)   | Moderación manual (mayor seguridad) vs. Automatizada (mayor velocidad). | Retrasos en la publicación de comentarios si la moderación es manual. |
| **HU7** (Plantillas)    | Plantillas complejas (flexibilidad) vs. Plantillas simples (rendimiento). | Dificultad para mantener consistencia visual al añadir muchas personalizaciones. |
| **HU9** (Roles)         | Roles granulares (control preciso) vs. Roles simples (facilidad de gestión). | Confusión en asignación de permisos si hay demasiados roles. |

### Acciones Recomendadas
1. **HU6**: Implementar un sistema híbrido (filtro automático + revisión manual para casos dudosos).
2. **HU7**: Usar caché para plantillas frecuentes y limitar personalizaciones avanzadas a roles específicos.
3. **HU9**: Documentar permisos claramente y usar herramientas de gestión de roles (ej: RBAC).