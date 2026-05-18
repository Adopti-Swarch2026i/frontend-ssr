# Auditoría de Seguridad - frontend-ssr

Basado en la teoría de Seguridad (CIA Triad, Tácticas y Patrones Arquitectónicos):

## Cumple

### Tácticas: Resistir Ataques
*   **Encrypt Data:** 
    *   El archivo `.env` de producción utiliza exclusivamente URLs seguras: `NEXT_PUBLIC_PETS_API_URL=https://localhost/api`, `NEXT_PUBLIC_CHAT_GRAPHQL_URL=https://localhost/api/chat/graphql`, `NEXT_PUBLIC_CHAT_WS_URL=wss://localhost/api/chat/ws`. Los endpoints internos (`PETS_API_URL_INTERNAL`, `CHAT_GRAPHQL_URL_INTERNAL`) también usan `https://gateway/api`.
    *   `next.config.ts` inyecta headers de seguridad en **todas** las rutas (`/:path*`):
        *   `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` (HSTS).
        *   `X-Content-Type-Options: nosniff`.
        *   `X-Frame-Options: DENY`.
        *   `Referrer-Policy: strict-origin-when-cross-origin`.
*   **Authenticate Actor / Identify Actors:** El uso de `firebase` y `firebase-admin` en `package.json` y la configuración en `.env` evidencian autenticación de usuarios vía Firebase Auth. El endpoint `/api/session` valida `idToken` y emite cookie de sesión.
*   **Limit Access:** El build es "standalone" de Next.js, reduciendo la superficie de ataque. Imágenes remotas restringidas a dominios HTTPS conocidos (`images.unsplash.com`, `res.cloudinary.com`, `lh3.googleusercontent.com`).
*   **Change Default Settings:** 
    *   `NEXT_TELEMETRY_DISABLED=1` deshabilita telemetría.
    *   El contenedor corre con usuario sin privilegios (`nextjs` del grupo `nodejs`), no como root.
    *   Validación de entorno con Zod (`src/lib/env.ts`): en producción, valores inválidos lanzan excepción en lugar de caer a defaults inseguros.

### Cookies de sesión (endurecidas)
*   La cookie `__session` emitida en `src/app/api/session/route.ts` ahora configura:
    *   `httpOnly: true`
    *   `secure: true` (forzado en producción vía `SESSION_COOKIE_SECURE=true` o detección de `X-Forwarded-Proto: https`)
    *   `sameSite: "strict"` (elevado de `lax` a `strict` para endpoints sensibles)
    *   `path: "/"`

### Tácticas: Detectar Ataques / Recuperar
*   **Maintain Audit Trail:** Next.js genera logs de acceso y errores. El healthcheck del contenedor verifica disponibilidad del servidor SSR.

## No Cumple / Gaps conocidos
*   **Content-Security-Policy (CSP):** Aunque existen headers HSTS, X-Frame y X-Content-Type, no se observa un header `Content-Security-Policy` en `next.config.ts`. Esto deja abierta la superficie para XSS en caso de inyección de scripts. Recomendación: añadir una política CSP restrictiva.
*   **Variables `NEXT_PUBLIC_*` en build-time:** Los valores `NEXT_PUBLIC_*` se *inlinean* en el bundle del cliente durante `next build`. Si se compila sin el `.env` correcto (por ejemplo, con defaults `http://`), el cliente quedaría con URLs inseguras embebidas. Mitigación: el pipeline de CI/CD debe validar que ninguna `NEXT_PUBLIC_*` comience con `http://` antes del build.
*   **No hay rate limiting embebido:** A nivel de aplicación Next.js no se observa middleware de rate limiting para `/api/session` o GraphQL proxy, aunque esto puede (y debe) complementarse en el gateway NGINX.

## Decisiones del Laboratorio 5
*   **Aplicación del Secure Channel Pattern en este servicio:** Toda la superficie de comunicación del frontend ahora exige HTTPS/WSS. Se eliminaron las URLs `http://` y `ws://` del `.env` de producción. Los headers de seguridad (`HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`) se declararon en `next.config.ts` como defensa en profundidad, independientemente de que NGINX también los inyecte. Las cookies de sesión se endurecieron a `Secure; HttpOnly; SameSite=Strict`.
