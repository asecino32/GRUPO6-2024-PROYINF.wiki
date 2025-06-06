## 1) Identificación de 3 Concerns del Cliente y Atributos de Calidad
### a) Concern 1: Mantener la integridad y moderación de comentarios

-  Atributo de calidad: Disponibilidad (evitar comentarios inapropiados que afecten la experiencia) + Seguridad (control de acceso).

- Impacto en arquitectura:
     - Necesidad de un módulo de moderación (ej: filtro automático o cola de revisión).
     - Trade-off: Mayor latencia en la publicación de comentarios vs. calidad del contenido.

 ### b) Concern 2: Flexibilidad en la creación de boletines

- Atributo de calidad: Modificabilidad (plantillas personalizables) + Usabilidad (interfaz intuitiva).

- Impacto en arquitectura:
     - Uso de un sistema de plantillas basado en componentes reutilizables.
     - Trade-off: Complejidad al añadir nuevas plantillas vs. velocidad de creación.

### c) Concern 3: Gestión segura de roles y permisos

- Atributo de calidad: Seguridad (autorización) + Interoperabilidad (integración con sistemas de autenticación).

- Impacto en arquitectura:
     - Implementar un servicio de roles (ej: RBAC - Role-Based Access Control).

- Riesgo: Sobrecarga de permisos si no se escalan correctamente.