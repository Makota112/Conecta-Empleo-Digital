# Proyecto Conecta-Empleo-Digital

Este repositorio contiene el proyecto práctico del certificado de profesionalidad
IFCD0110 "Confección y publicación de páginas web", desarrollado en
colaboración con las empresas LOBITO S.L. y MARKETING TALENT S.L., asociadas
a Smartmind & Talento Digital.

El objetivo es construir un portal web profesional en WordPress enfocado a la
empleabilidad digital, la formación y la conexión entre talento y empresas.

---

## 1. Estructura del repositorio

- `docs/` → Documentación del proyecto (brief, guía de prácticas, documentación técnica, manual de usuario).
- `wordpress/` → Estructura de WordPress para desarrollo local.
  - `wp-content/themes/tema-base/` → Solo referencia (no modificar).
  - `wp-content/themes/conecta-empleo-child/` → Tema hijo donde se trabajará todo el CSS, PHP y plantillas.
- `equipos/` → Recursos específicos de cada equipo:
  - `equipos/lobito/` → Branding, wireframes, guías de estilo.
  - `equipos/marketing/` → Contenidos, SEO, informes de métricas.
- `herramientas/` → Checklists y notas de apoyo (Trello/Notion, migración a hosting, accesibilidad, SEO).

---

## 2. Ramas de trabajo

- `main` → Versión estable del proyecto.
- `develop` → Integración de nuevas funcionalidades antes de pasar a `main`.
- `lobito-dev` → Rama de equipo para LOBITO S.L.
- `marketing-dev` → Rama de equipo para MARKETING TALENT S.L.

Cada alumno creará su propia rama personal:
- Equipo LOBITO: `feature/lobito-[tu-nombre]`
- Equipo MARKETING: `feature/marketing-[tu-nombre]`

Ejemplo:
- `feature/lobito-cristina`
- `feature/marketing-macarena`

---

## 3. Flujo básico de trabajo (alumno)

1. Clonar el repositorio:  
   ```bash
   git clone [URL_DEL_REPOSITORIO]
