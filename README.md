# Pequeños Mordiscos — Sitio web, Privacidad y Términos

> **Estado: OBSOLETO / DUPLICADO (2026-12-26).** Este repo ya no es la fuente de
> verdad. La web legal vigente de la app (Poquito a Poco, antes Pequeños
> Mordiscos) se mantiene en `tinytasste/docs/web/` y se publica en
> https://tinytasste-e56b8.web.app (`/privacidad`, `/terminos`,
> `/eliminar-cuenta`, y `/pt` para portugués).
> Las páginas de aquí corresponden a la v1.0.3 (septiembre 2026): marca antigua,
> sin consentimiento art. 9 RGPD, sin página de borrado de cuenta y sin pt-PT.
> No publicar cambios legales aquí. Decisión pendiente del dueño en
> `docs/PLAN-ACCION-2026-12-26.md`.

Sitio público histórico de **Pequeños Mordiscos** (TinyTasste), GitHub Pages
desde `/ (root)`: https://github.com/danigonlinea/tinytasste-privacy.

## URLs vigentes (usar estas en Play Console y consentimiento de Google)

| Campo | URL |
|---|---|
| Application home page | `https://tinytasste-e56b8.web.app/` |
| Application privacy policy link | `https://tinytasste-e56b8.web.app/privacidad` |
| Application Terms of Service link | `https://tinytasste-e56b8.web.app/terminos` |
| Account deletion | `https://tinytasste-e56b8.web.app/eliminar-cuenta` |

## URLs antiguas (legacy, no usar en consolas)

| Campo | URL |
|---|---|
| Application home page | `https://danigonlinea.github.io/tinytasste-privacy/` |
| Application privacy policy link | `https://danigonlinea.github.io/tinytasste-privacy/privacy/` |
| Application Terms of Service link | `https://danigonlinea.github.io/tinytasste-privacy/terms/` |

Contacto: tinytasste@gmail.com

## Estructura

```
index.html          # landing / home (legacy)
privacy/index.html  # política de privacidad (legacy)
terms/index.html    # términos del servicio (legacy)
docs/PLAN-ACCION-2026-12-26.md  # plan y decisión pendiente
```

## Desarrollo local

```bash
npx serve .
# o
python3 -m http.server 8080
```

## Despliegue

Push a `main` → GitHub Pages publica automaticamente (1-2 min).
