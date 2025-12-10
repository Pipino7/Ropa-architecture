# 🏗️ IsaModa – Manual de Arquitectura Backend  
**Versión:** 1.0  
**Última actualización:** _(agrega fecha)_  
**Autor:** Equipo IsaModa / Felipe

---

# 🎯 1. Propósito de este documento
Este repositorio existe para **documentar**, **estandarizar** y **unificar** todas las reglas de arquitectura, diseño y organización del backend de IsaModa.

Aquí encontrarás:

- Las bases del stack tecnológico  
- Los principios de diseño del backend  
- Las convenciones para crear nuevos módulos  
- El estándar de permisos, roles y autenticación  
- La metodología para escalar el proyecto  
- Las reglas que se deben cumplir siempre  

El objetivo principal es que **cualquier desarrollador**, presente o futuro, pueda entender:

> Cómo se construye el backend de IsaModa, cómo se crean nuevos módulos y qué reglas debe seguir cada parte del sistema.

---

# 🧱 2. Qué resuelve este documento
Este documento evita:

- Arquitecturas improvisadas  
- Módulos hechos de distinta forma  
- Permisos definidos desordenadamente  
- Rutas sin estándares  
- Código mezclado o duplicado  
- Estructuras inconsistentes en la BD  
- Lógica de negocio repartida por toda la app  
- Fragmentación entre desarrolladores  
- Pérdida de conocimiento cuando pasa el tiempo  

La meta es tener un backend:

- modular  
- escalable  
- limpio  
- mantenible  
- entendido por todos  
- preparado para crecer  

---

# 🧭 3. Filosofía del Backend IsaModa
Estas son las **7 reglas fundamentales** que definen el backend:

### 1) Simpleza sobre complejidad innecesaria  
Cada módulo debe ser lo más simple posible.  
DDD se usa cuando aporta claridad, no por moda.

---

### 2) Arquitectura Hexagonal estricta  
Separación total entre:

- domain  
- application  
- infrastructure  

Nada de Prisma, Fastify o HTTP dentro del dominio.

---

### 3) Módulos completamente independientes  
Cada módulo (ventas, inventario, usuarios, etc) debe tener:

- su propio dominio  
- sus permisos  
- sus casos de uso  
- su prisma schema  
- sus rutas  
- sus controladores  
- sus tests  

Los módulos no deben depender entre sí, salvo mediante interfaces.

---

### 4) Todo es predecible  
Abrir cualquier módulo debe ser suficiente para encontrar:

- lógica  
- permisos  
- rutas  
- repositorios  
- casos de uso  
- esquemas Prisma  

Nada debe estar “escondido”.

---

### 5) Lógica de negocio pura en el dominio  
Las reglas de negocio viven en entidades y value objects.

Nunca en:

- controladores  
- prisma repos  
- rutas  
- mappers  
- middlewares  

---

### 6) Prisma y Fastify solo en los adapters  
Los frameworks son reemplazables.  
La lógica de negocio no depende de ellos.

---

### 7) Seguridad por diseño  
El sistema debe soportar:

- múltiples roles por usuario  
- permisos modulares  
- JWT Access + Refresh Token  
- middlewares de autorización  
- validación estricta  
- auditoría futura  

---

# 🔧 4. Alcance del manual
Este repositorio documenta:

- Backend IsaModa  
- Estándares de arquitectura  
- Estructura de módulos  
- RBAC (Roles & Permisos)  
- DI (Dependency Injection)  
- Arquitectura Hexagonal + DDD  
- Uso de Prisma  
- Integración con Fastify  
- Lineamientos de testing  
- Convenciones de naming  

No cubre:

- Frontend  
- DevOps, Docker o infraestructura  
- UI/UX  
- Reglas comerciales del negocio  

---

# 🧪 5. Para quién está escrito este manual
Este documento está pensado para:

- Felipe (creador del sistema)  
- Futuro equipo de desarrolladores  
- Colaboradores externos  
- Nuevos miembros del proyecto  
- Cualquier persona que necesite entender el backend

Este manual permite que cualquier desarrollador pueda integrarse sin depender de conocimiento oral o memoria histórica.

---

# 🚀 6. Objetivo final del proyecto
Construir un backend:

- Modular  
- Escalable  
- Mantenible  
- Seguro  
- Documentado  
- Extensible  
- De calidad empresarial  

El backend IsaModa debe crecer sin volverse inmanejable ni comprometer su calidad.

---

# ⚠️ 7. Qué NO se permite (anti-patterns)
Para mantener claridad y calidad, quedan prohibidos:

- Lógica de negocio en controladores  
- Prisma embebido en casos de uso  
- Fastify dentro del dominio  
- Acceso directo a Prisma desde controllers  
- Consultas raw dispersas  
- Permisos hardcoded en middlewares  
- Carpetas sin estructura estándar  
- Mezclar DTOs con entidades de dominio  
- Rutas declaradas fuera de sus módulos  
- Modelos sin migraciones  
- Saltarse el contenedor de dependencias  

---

# 🏁 8. Conclusión
Este documento es la **piedra angular** del backend IsaModa.  
Aquí se establecen los principios y reglas que permiten:

- trabajar ordenado  
- crecer sin problemas  
- agregar módulos con facilidad  
- mantener el código limpio  
- evitar deuda técnica  
- integrar desarrolladores sin fricción  

Cada decisión técnica del backend debe alinearse con esta introducción.

