<div align="center">

[English](README.md) · [Português](README.pt.md) · **🌐 Español**

<img src="assets/banner.svg" alt="Documentación para Estructurar Proyectos en Vibe Coding — Matheus Mello" width="100%">

*Ocho documentos para escribir antes de pedir una sola línea de código a la IA, para que tu agente construya lo que decidiste en vez de inventar lo que adivinó: producto, diseño, arquitectura, datos, seguridad, estilo de código, pruebas y cómo trabaja la IA contigo.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
<a href="https://wa.me/351920102358"><img src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/docs-for-webapps?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Empieza antes de la primera línea de código

Cuando la IA "inventa" cosas al programar, normalmente es porque nadie le dijo qué construir. Un prompt más largo no lo arregla: el prompt desaparece en la siguiente sesión. Lo que lo arregla es dejar por escrito, en archivos que el agente lee antes de tocar nada, todo lo que no debería adivinar.

| # | Documento | Define | Rellénalo cuando |
|---|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Producto: qué construyes, para quién, y qué queda fuera | Primero, siempre |
| 2 | [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) | Diseño: colores, fuentes, espacios y componentes | Justo después del PRD |
| 3 | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Arquitectura: con qué está hecho y dónde va cada cosa | Con el PRD en la mano |
| 4 | [`docs/DATABASE.md`](docs/DATABASE.md) | Datos: qué se guarda y cómo se relaciona | Antes de cualquier pantalla que guarde datos |
| 5 | [`docs/SECURITY.md`](docs/SECURITY.md) | Seguridad: quién entra y qué puede tocar cada rol | Desde el primer día |
| 6 | [`docs/CODE_STYLE.md`](docs/CODE_STYLE.md) | Estilo de código: todo parece escrito por la misma persona | Con la tecnología elegida |
| 7 | [`docs/TESTING.md`](docs/TESTING.md) | Pruebas: qué no puede fallar nunca | Derivado de los recorridos del PRD |
| 8 | [`AGENTS.md`](AGENTS.md) | Cómo trabaja el agente de IA contigo | Al final: resume el paquete |

> **Cuando el proyecto crezca**, añade los seis extras en `docs/`: `UX_FLOWS.md` (recorridos del usuario), `API.md` (rutas), `DECISIONS.md` (lo que ya se decidió), `ROADMAP.md` (qué va antes), `DEPLOYMENT.md` (cómo publicar y volver atrás) y `CHANGELOG.md` (qué cambió en cada versión).

Cada plantilla es genérica, en portugués de Brasil, con campos `[PREENCHER]`, reglas claras para el agente y un **prompt de relleno** al final del archivo, listo para pegar en una IA y generar el documento desde una descripción corta de tu proyecto. Los nombres de archivo quedan en inglés para que cualquier herramienta los reconozca; el contenido, escríbelo en tu idioma.

## 🧱 Cómo está montado el paquete

```
tu-proyecto/
├── AGENTS.md        # Lo leen primero Codex, Cursor y la mayoría de agentes
├── CLAUDE.md        # Entrada de Claude Code: apunta a AGENTS.md
├── docs/
│   ├── PRD.md
│   ├── DESIGN_SYSTEM.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── SECURITY.md
│   ├── CODE_STYLE.md
│   ├── TESTING.md
│   ├── UX_FLOWS.md      # extra: recorridos del usuario
│   ├── API.md           # extra: contrato de la API
│   ├── DECISIONS.md     # extra: registro de decisiones
│   ├── ROADMAP.md       # extra: qué va antes
│   ├── DEPLOYMENT.md    # extra: publicación y rollback
│   └── CHANGELOG.md     # extra: cambios por versión
└── src/
```

Cada documento abre con su regla de guarda ("lo que no está aquí no se construye sin preguntar"), define sus campos y cierra con las reglas que el agente debe seguir y su prompt de relleno. El `AGENTS.md` trae el método de trabajo: un prompt de arranque que rellena todos los documentos pregunta a pregunta, un ciclo de 4 pasos para cada tarea (leer → planificar → construir por trozos → comprobar y registrar) y un prompt de revisión para ejecutar antes de dar algo por hecho.

## 🔌 Funciona con

Claude Code, Cursor, Codex y cualquier agente que lea `AGENTS.md` o `CLAUDE.md` en la raíz del proyecto. En constructores en el navegador, como Lovable, los documentos funcionan como la especificación que pegas en los prompts; el flujo completo del agente vale en las herramientas de código. No necesita clave de API ni servicio externo: el paquete es Markdown puro.

## 📦 Cómo usarlo

### Cópialo en un proyecto nuevo

```bash
git clone https://github.com/matheusmello00/docs-for-webapps.git
cp -R docs-for-webapps/AGENTS.md docs-for-webapps/CLAUDE.md docs-for-webapps/docs tu-proyecto/
```

### Rellena los documentos con tu IA

Pega el prompt de arranque del `AGENTS.md` en tu agente, describe tu idea en dos o tres frases y responde una pregunta cada vez. Revisa cada documento antes de pasar al siguiente. Pide código solo cuando los ocho estén revisados.

### Después, trabaja en el ciclo de 4 pasos

1. **Leer primero** — el agente lee `AGENTS.md` y los documentos relevantes y señala conflictos.
2. **Planificar** — archivos que toca, cambios en datos/API, pruebas que añade, qué puede romperse. Tú apruebas.
3. **Construir por trozos** — un paso cada vez, mostrado antes del siguiente.
4. **Comprobar y registrar** — pruebas, linter, tipos y compilación en verde; documentos actualizados en el mismo cambio.

## 🚀 Monté mis web apps con este modelo

Utilicé este modelo de documentación para estructurar mis propias web apps — herramientas de producto como **Smart Prioritizer**, **Product Builder Canvas**, **Planner Docs** y **Agent.MD**, publicadas en mi portfolio en [matheusmello.lovable.app](https://matheusmello.lovable.app). Escribir los ocho documentos antes fue lo que mantuvo cada app coherente de la primera a la última pantalla: el agente dejó de adivinar el producto, el modelo de datos y la identidad visual, porque todo ya estaba decidido en archivos que lee antes de programar.

## 🙏 Créditos

El framework de los 8 documentos fue popularizado por [Diego García (@diegoeldemarketing)](https://www.instagram.com/diegoeldemarketing/) en su contenido sobre vibe coding. Este repositorio es mi edición expandida, en portugués de Brasil, de ese framework: plantillas reescritas, prompts de relleno dentro de cada archivo y guardas extra (campos derivados, pruebas de aislamiento entre usuarios, RGPD, tokens de diseño y modo oscuro, convenciones de git y registro de decisiones).

## 📄 Licencia

MIT — cópialo, adáptalo, úsalo en tus proyectos. Ver [LICENSE](LICENSE).

## 👤 Autor

Hecho por [Matheus Mello](https://github.com/matheusmello00)
