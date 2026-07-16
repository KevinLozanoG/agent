# Agente Rumbo — Consola IROP (prototipo)

Mini consola web para el ejecutivo de call center + agente de reacomodo (rebooking) impulsado por Claude, desplegable en Vercel.

## Estructura

- `index.html` — la consola del ejecutivo (frontend estático)
- `api/chat.js` — función serverless que llama a la API de Anthropic (la API key nunca llega al navegador)
- `package.json` — Vercel instala `@anthropic-ai/sdk` en la nube al desplegar

## Desplegar en Vercel

1. Crea una cuenta en [vercel.com](https://vercel.com) si no tienes.
2. **Opción A — con GitHub:** sube esta carpeta a un repo y en Vercel usa *Add New → Project → Import* desde GitHub.
   **Opción B — con CLI:** instala Node desde [nodejs.org](https://nodejs.org), luego:
   ```sh
   npm i -g vercel
   cd agente-rumbo
   vercel login
   vercel --prod
   ```
3. En el dashboard de Vercel → tu proyecto → **Settings → Environment Variables**, agrega:
   - `ANTHROPIC_API_KEY` = tu API key de [platform.claude.com](https://platform.claude.com)
4. Redespliega (o el primer deploy después de agregar la variable) y comparte el link.

## Notas

- El agente simula datos de vuelos y reglas (es un prototipo sin acceso a sistemas reales).
- Guardrails: nada se "envía" al pasajero sin confirmación del ejecutivo (AC2), declara baja confianza sin inventar reglas (AC3), y los casos con asistencia reducida quedan en «Pendiente — revisión humana» (AC4).
