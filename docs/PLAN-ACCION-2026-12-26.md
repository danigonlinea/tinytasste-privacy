# Plan de acción — tinytasste-privacy (2026-12-26)

## Veredicto: repo duplicado y obsoleto (no es la fuente de verdad)

La web legal vigente de la app vive en `tinytasste/docs/web/` y se publica en
Firebase Hosting: `https://tinytasste-e56b8.web.app` (ES y PT).

| | Este repo (legacy) | Fuente vigente (`tinytasste/docs/web`) |
|---|---|---|
| Páginas | 3 HTML (2069 palabras) | 8 HTML (9794 palabras): ES + PT-PT |
| Último commit | `bf7618a` 2026-09-10 | `e4231f3` 2026-12-26 |
| Marca / versión | "Pequeños Mordiscos", v1.0.3 | "Poquito a Poco", v1.0.19 |
| Contacto | tinytasste@gmail.com | danigonlinea@gmail.com (app) / tinytasste@gmail.com (web) |
| RGPD art. 9 | no | sí (consentimiento explícito revocable) |
| Borrado de cuenta | no | `/eliminar-cuenta` y `/pt/eliminar-conta` |
| pt-PT | no | `/pt`, `/pt/privacidade`, `/pt/termos`, `/pt/eliminar-conta` |
| Enlazado desde | solo este repo | `src/config/brand.ts` (`LEGAL_URLS`), `docs/legal/eipd-dpia.md` |

Comprobado hoy: las 3 URLs de GitHub Pages responden HTTP 200 y no están
referenciadas en ningún archivo de `tinytasste`. Solo pueden seguir vivas en
consolas externas: Play Console (Política de privacidad) y Google Cloud
Console (OAuth consent screen → Privacy policy URL).

## Decisión propuesta al dueño

**Recomendación A — retirar la web antigua (no borrar todavía):**
1. Confirmar en Play Console y en la pantalla de consentimiento OAuth que la
   URL apunta a `https://tinytasste-e56b8.web.app/privacidad` (gate humano).
2. Con 0 referencias externas: redirigir las 3 páginas antiguas a la URL
   vigente (meta refresh + canonical) o archivar el repo y desactivar Pages.
3. Actualizar la descripción del repo (aún dice "Pequeños Mordiscos").

**Opción B — mantener este repo como espejo (no recomendada):** obliga a
duplicar 4 páginas × 2 idiomas y ya ha divergido en versión, marca, email,
art. 9 RGPD y pt-PT; riesgo legal de servir una política desactualizada.

## Hecho hoy (100% seguro y reversible)

- Aviso de obsolescencia en `index.html`, `privacy/index.html` y
  `terms/index.html` con enlace a la política/términos vigentes. Contenido
  antiguo intacto.
- `README.md`: marca este repo como legacy y nombra la fuente de verdad.
- Este plan.

## Pendiente / por revisar (humano)

- [ ] Verificar URL de política en Play Console y en OAuth consent screen.
- [ ] Decidir A vs B; si A, redirección (reversible) o archivo (irreversible
      sin confirmar referencias externas).
- [ ] Actualizar descripción de GitHub del repo.

## Por implementar solo si se elige B

- Portar ES+PT desde `tinytasste/docs/web`, corregir erratas detectadas
  (`rel="cañonical"`, "está política", "comunicaciónes", "diseno") y unificar
  contacto. Este repo no tiene CI; añadir comprobación de enlaces si sigue vivo.
