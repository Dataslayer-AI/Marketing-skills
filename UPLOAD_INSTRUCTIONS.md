# Cómo publicar este repositorio en GitHub

Instrucciones paso a paso. No necesitas instalar nada — todo se hace
desde el navegador en github.com.

---

## Paso 1 — Crear el repositorio

1. Ve a https://github.com/new
2. Rellena estos campos:
   - **Owner:** dataslayer (la cuenta de la organización)
   - **Repository name:** `skills`
   - **Description:** `Marketing agent skills powered by real data. Connect Claude to your actual marketing platforms via Dataslayer MCP.`
   - **Visibility:** Public
3. Deja desmarcado "Add a README file" — ya lo tienes en el zip
4. Haz clic en **Create repository**

---

## Paso 2 — Subir los ficheros

GitHub te mostrará la pantalla de repositorio vacío.

1. Haz clic en **uploading an existing file** (el enlace que aparece en la pantalla vacía)
2. Arrastra toda la carpeta `dataslayer-skills/` directamente a la zona de drop
   — GitHub subirá la estructura de carpetas completa
3. En el campo "Commit changes":
   - Title: `Initial release — 5 marketing skills with Dataslayer MCP`
   - Description: `ds-paid-audit, ds-channel-report, ds-seo-weekly, ds-content-perf, ds-churn-signals`
4. Haz clic en **Commit changes**

---

## Paso 3 — Añadir los topics (mejora la visibilidad en GitHub Search)

1. En la página del repo, haz clic en el icono de engranaje junto a "About"
2. En el campo "Topics", añade estos uno a uno:
   - `claude-code`
   - `mcp`
   - `marketing`
   - `claude`
   - `agent-skills`
   - `analytics`
   - `paid-media`
   - `seo`
3. Haz clic en **Save changes**

---

## Paso 4 — Editar la descripción del repo

En la misma ventana de "About":
- **Website:** https://dataslayer.ai/mcp
- **Description:** ya está rellenada del paso 1

---

## Paso 5 — Verificar que todo está bien

El repositorio debería verse así:

```
dataslayer/skills
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── dataslayer-config.example.json
├── .gitignore
├── skills/
│   ├── ds-brain/SKILL.md
│   ├── ds-report-pdf/SKILL.md
│   ├── ds-paid-audit/SKILL.md
│   ├── ds-channel-report/SKILL.md
│   ├── ds-seo-weekly/SKILL.md
│   ├── ds-content-perf/SKILL.md
│   └── ds-churn-signals/SKILL.md
└── agents/
    ├── ds-agent-paid.md
    ├── ds-agent-organic.md
    ├── ds-agent-content.md
    └── ds-agent-retention.md
```

---

## Paso 6 — Enviar a las listas curadas (hacer después de publicar)

Una vez publicado, abrir un PR en estos dos repositorios para aparecer
en los curated lists del ecosistema:

1. **VoltAgent/awesome-agent-skills**
   https://github.com/VoltAgent/awesome-agent-skills
   Añadir Dataslayer en la sección de data sources para marketing.

2. **ComposioHQ/awesome-claude-skills**
   https://github.com/ComposioHQ/awesome-claude-skills
   Añadir el repo en la sección de marketing/analytics skills.

---

## Tiempo estimado total: 15 minutos
