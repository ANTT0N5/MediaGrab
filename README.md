# Atelier IA

Estilista personal impulsado por IA. Subes una foto de frente y la aplicación:

> 🌐 **Landing page:** si activas GitHub Pages en este repo, el archivo `index.html` de la raíz sirve automáticamente como landing pública del proyecto. Es totalmente estático y autocontenido (un solo archivo, sin dependencias).

1. **Analiza tu colorimetría** (estación cromática: Primavera / Verano / Otoño / Invierno) detectando tono de piel, cabello y ojos.
2. **Edita tu foto real** cambiando **solo un atributo en cada variante** (peinado, color de ropa, tipo de prenda o accesorio). Tu cara y tu pose se mantienen intactas.
3. Te muestra **las 3 mejores combinaciones** según tu colorimetría y facciones, elegidas por la IA.

> 🔒 **Privacidad:** tu foto **no se almacena bajo ningún concepto** en el servidor. Solo está disponible en memoria mientras la página esté abierta y se envía a la IA únicamente para generar las variantes. Al cerrar la pestaña, todo se borra.

---

## ✨ Características

- **Análisis de colorimetría** con VLM (GLM-4V) — devuelve estación cromática, paleta de colores recomendados, colores a evitar y descripción de facciones.
- **Edición real de imagen** (no generación nueva) — usa `zai.images.generations.edit` para preservar tu cara y pose, modificando solo el atributo solicitado.
- **Galería precargada** — 31 variantes en paralelo: 7 peinados + 12 colores + 6 tipos de prenda + 6 accesorios.
- **Top 3 recomendaciones de la IA** — combinaciones completas justificadas con tu estación cromática.
- **Diseño minimalista** estilo Apple/Lovable, 100% responsive (móvil y escritorio).
- **Sin persistencia** — no hay base de datos, no se guardan fotos, no hay cuentas de usuario.

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend (Next.js 16 + TypeScript + Tailwind 4 + shadcn/ui)│
│  src/app/page.tsx                                           │
└──────────────┬──────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│  Backend (Next.js API Routes, en src/app/api/)              │
│                                                             │
│  POST /api/analyze    → VLM GLM-4V                          │
│                          (colorimetría + descripción)       │
│                                                             │
│  POST /api/recommend  → LLM (chat completions)              │
│                          (3 combinaciones óptimas)          │
│                                                             │
│  POST /api/edit       → zai.images.generations.edit         │
│                          (edita foto preservando la cara)   │
└─────────────────────────────────────────────────────────────┘
```

### Flujo

1. El usuario sube una foto → se convierte a base64 en memoria (nunca se guarda en disco).
2. `POST /api/analyze` con el base64 → recibe `{ colorimetry, person }`.
3. `POST /api/recommend` con la colorimetría + facciones → recibe 3 combinaciones.
4. Para cada recomendación: `POST /api/edit` con la foto original + prompt multi-eje (pelo + color + tipo + accesorio).
5. En paralelo (concurrencia 2 con retry exponencial): 31 × `POST /api/edit` para la galería, cada uno con un prompt de **un solo eje**.

---

## 🚀 Puesta en marcha

### Requisitos

- Node.js 20+ o Bun 1.3+
- Una cuenta de **Z.ai** con acceso a la API (proporciona `baseUrl` y `apiKey`)

### Instalación

```bash
# Clonar
git clone https://github.com/tu-usuario/atelier-ia.git
cd atelier-ia

# Instalar dependencias
bun install
# o
npm install
```

### Configuración

Crea un archivo `.z-ai-config` en la raíz del proyecto con tus credenciales de Z.ai:

```json
{
  "baseUrl": "https://api.tu-endpoint.com/v1",
  "apiKey": "TU_API_KEY"
}
```

> El SDK `z-ai-web-dev-sdk` busca este archivo en: `./.z-ai-config`, `~/.z-ai-config` o `/etc/.z-ai-config`.

### Desarrollo

```bash
bun run dev
# o
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

### Producción

```bash
bun run build
bun run start
```

### Lint

```bash
bun run lint
```

---

## 📁 Estructura del proyecto

```
.
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── analyze/route.ts     # VLM: colorimetría + descripción
│   │   │   ├── edit/route.ts        # Edición de imagen (preserva cara)
│   │   │   └── recommend/route.ts   # LLM: 3 combinaciones óptimas
│   │   ├── layout.tsx
│   │   ├── page.tsx                  # UI principal (3 pantallas)
│   │   └── globals.css
│   ├── lib/
│   │   ├── stylist.ts               # Tipos + catálogo de estilos
│   │   ├── db.ts
│   │   └── utils.ts
│   ├── components/ui/                # Componentes shadcn/ui
│   └── hooks/
├── prisma/schema.prisma             # No usado en esta app (sin BD)
├── public/
├── package.json
└── README.md
```

---

## 🛠️ Tecnologías

| Capacidad | Servicio |
|---|---|
| Framework | Next.js 16 (App Router) |
| Lenguaje | TypeScript 5 |
| Estilos | Tailwind CSS 4 + shadcn/ui |
| Análisis facial + colorimetría | VLM GLM-4V vía `z-ai-web-dev-sdk` |
| Recomendaciones | LLM (chat completions) vía `z-ai-web-dev-sdk` |
| Edición de imagen (Try-On) | `zai.images.generations.edit` |
| Animaciones | Framer Motion |
| Iconos | Lucide React |

---

## 🔒 Privacidad

- **No hay base de datos** — no se persiste ninguna foto ni dato de usuario.
- **No hay cookies de seguimiento** — solo la sesión técnica de Next.js.
- **La foto se procesa en memoria** — se convierte a base64 en el navegador y se envía directamente a las APIs de IA. No se guarda en disco en el servidor.
- **Al cerrar la pestaña**, todos los datos en memoria se borran.
- **Las variantes generadas** (también en base64) viven solo en el navegador del usuario hasta que cierre la página o pulse "Empezar de nuevo".

---

## ⚠️ Limitaciones conocidas

- **Edición de IA generativa**: el modelo preserva la cara en la mayoría de los casos, pero en algunas imágenes (iluminación extrema, ángulos poco habituales) puede haber ligeras variaciones. No es un face-swap exacto.
- **Rate limits**: las APIs de IA tienen límites de peticiones. El cliente implementa retry con backoff exponencial (4 intentos, 2s/4s/8s) y concurrencia limitada a 2.
- **Tiempos de generación**: cada variante tarda ~15-20s. Las 31 variantes + 3 recomendaciones se completan en ~5-8 minutos. El usuario puede navegar la galería mientras se van rellenando.

---

## 🗺️ Roadmap

- [ ] Exportar combinaciones favoritas a PDF
- [ ] Modo "comparar dos variantes lado a lado"
- [ ] Soporte para accesorios más finos (maquillaje, joyería)
- [ ] Integración opcional con face-swap (Replicate / fal.ai) para fidelidad 100%
- [ ] PWA con instalación offline

---

## 📄 Licencia

MIT — libre uso, modificación y distribución. Ver [LICENSE](LICENSE).

---

## 🙋‍♀️ Créditos

Hecho con [Z.ai](https://z.ai) y su SDK `z-ai-web-dev-sdk`.
