[README.md](https://github.com/user-attachments/files/36069031/README.md)
# Meta Ads Skills para productos digitales

Dos skills para [Claude](https://claude.ai) pensadas para quien vende productos digitales (ebooks, planners, workbooks) con publicidad en Meta (Facebook e Instagram).

| Skill | Para qué sirve |
|---|---|
| `meta-politicas-salud-mental` | Revisa anuncios sobre psicología, salud mental y bienestar contra las políticas de Meta antes de lanzarlos, y propone reescrituras. |
| `meta-optimizacion-campanas` | Analiza campañas y decide qué pausar, escalar, esperar o arreglar, midiendo contra la ganancia real por venta. |

## Cómo instalarlas
1. Descargá este repositorio (botón **Code → Download ZIP**).
2. Comprimí cada carpeta de `skills/` en un `.zip` y renombralo a `.skill`, o cargá la carpeta donde Claude gestiona sus skills.
3. En Claude Code, copiá las carpetas a `~/.claude/skills/`.

## Importante
- Las políticas de Meta cambian. La skill de políticas vuelve a consultar la fuente oficial antes de dar un veredicto, pero **no garantiza la aprobación** de los anuncios y **no es asesoría legal**.
- Los umbrales de la skill de optimización son valores iniciales, no reglas de Meta. Ajustalos con tus propios datos.
- La skill de optimización necesita el conector de Meta Ads para leer métricas reales.
- Las skills recomiendan; **nunca cambian ni pausan campañas sin confirmación**.

## Estructura
```
skills/
├── meta-politicas-salud-mental/SKILL.md
└── meta-optimizacion-campanas/SKILL.md
```
