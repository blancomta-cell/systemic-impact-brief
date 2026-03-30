# dot. Systemic Impact Brief Builder

Landing + formulario + endpoint OpenAI listos para desplegar en Vercel.

## Qué incluye

- Landing inspirada en dot.
- Formulario real en portada.
- Endpoint `POST /api/systemic-impact-brief` con OpenAI Responses API.
- Vista previa del primer brief generado.
- Proyecto con App Router de Next.js.

## Requisitos

- Node.js 20.9 o superior.
- Una API key de OpenAI.

## Arranque local

```bash
npm install
cp .env.example .env.local
```

Rellena `.env.local`:

```bash
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4.1
```

Después:

```bash
npm run dev
```

La app quedará en `http://localhost:3000`.

## Despliegue en Vercel

1. Sube esta carpeta a GitHub.
2. En Vercel, importa el repositorio.
3. Añade estas variables de entorno en el proyecto:
   - `OPENAI_API_KEY`
   - `OPENAI_MODEL` (opcional, por ejemplo `gpt-4.1`)
4. Despliega.

## Estructura

```txt
app/
  api/systemic-impact-brief/route.js
  globals.css
  layout.js
  page.js
components/
  dot-systemic-impact-landing.jsx
  ui/button.jsx
  ui/card.jsx
```

## Siguiente mejora lógica

- Añadir segunda pantalla conversacional.
- Guardar sesiones y briefs.
- Enviar resultados por email.
- Conectar CTA con dot.
