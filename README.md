<div align="center">

<a href="http://147.79.117.24/"><img src="assets/home.png" alt="Web de César Ramón" width="100%" /></a>

# Car Installer AI Web

**La web de un instalador de car audio con un asistente que responde precios y servicios.**

Web para César Ramón, instalador de audio y accesorios para coches en Madrid.
Su asistente RAG contesta las consultas de los clientes con la información real del negocio mientras él trabaja.

[Demo](http://147.79.117.24/) · [Backend](backend/main.py) · [Portfolio](https://marcoscarbajoechalecu.github.io/Portfolio/)

</div>

---

## Por qué

César recibía por WhatsApp las mismas preguntas una y otra vez (precios, servicios, zonas) mientras estaba con las manos dentro de un coche. Necesitaba algo que respondiera por él con sus precios reales, no con respuestas genéricas.

La web presenta el negocio y trae un chat que solo usa la base de conocimiento de César. Si no sabe algo, manda al cliente a su teléfono.

## Cómo funciona

```
React (chat) → POST /chat → FastAPI → LangChain → ChromaDB → Claude Haiku (OpenRouter) → respuesta
```

1. Al arrancar, el backend lee `backend/conocimiento.txt` (servicios, precios, zonas y contacto) y lo parte en fragmentos de 500 caracteres.
2. Calcula los embeddings con HuggingFace (`paraphrase-multilingual-MiniLM-L12-v2`) y los guarda en ChromaDB.
3. Para cada mensaje recupera los 3 fragmentos más cercanos.
4. Claude Haiku, vía OpenRouter, responde con ese contexto: en español, en texto plano y sin inventar precios.

<p align="center">
  <img src="assets/chat.png" alt="Asistente de la web" width="70%" />
</p>

## Funcionalidades

- **Asistente RAG** que responde con los precios y servicios reales del negocio.
- **Embeddings multilingües**: encuentra la respuesta aunque el cliente lo pregunte con otras palabras.
- **Respuesta segura** si no sabe algo: remite al teléfono de César en lugar de improvisar.
- **Web completa del negocio**: servicios, galería de trabajos, zona de cobertura, cómo trabaja y contacto por WhatsApp.
- **Contenedores Docker** para frontend y backend, desplegados con Dokploy en un VPS propio.

## Stack

- **React 18 + Vite**: frontend de la web y del chat.
- **Tailwind CSS**: estilos.
- **FastAPI**: API del asistente (`POST /chat`).
- **LangChain**: cadena RAG que une recuperación, prompt y modelo.
- **ChromaDB**: base vectorial en memoria.
- **HuggingFace Embeddings**: modelo multilingüe de sentence-transformers.
- **Claude Haiku vía OpenRouter**: el modelo que redacta la respuesta.
- **Docker + Dokploy**: despliegue en VPS propio, con Nginx sirviendo el frontend.

## Primeros pasos

Necesitas Node.js 20, Python 3.13 (las versiones de los Dockerfile) y una clave de OpenRouter.

```bash
# Clona el repo
git clone https://github.com/MarcosCarbajoEchalecu/car-installer-ai-web.git
cd car-installer-ai-web

# Frontend
npm install
npm run dev

# Backend (en otra terminal)
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Crea `backend/.env` con tu clave de OpenRouter (está en `.gitignore`):

```env
OPENAI_API_KEY=tu_clave_de_openrouter
OPENAI_API_BASE=https://openrouter.ai/api/v1
```

El chat llama a la URL de producción. Para probarlo en local, cambia la URL de `fetch` en `src/components/ChatBot.jsx` por `http://localhost:8000/chat`.

## Comandos

| Comando | Acción |
| --- | --- |
| `npm install` | Instala las dependencias del frontend |
| `npm run dev` | Arranca Vite en `localhost:5173` |
| `npm run build` | Genera la web en `./dist/` |
| `npm run preview` | Sirve la build en local |
| `uvicorn main:app --reload` | Arranca la API en `localhost:8000` (desde `backend/`) |
| `docker build -f Dockerfile.frontend -t cr-web .` | Imagen del frontend con Nginx |
| `docker build -t cr-api backend` | Imagen del backend |

## Estructura del proyecto

```
car-installer-ai-web/
├── src/
│   ├── components/            # Secciones de la web y ChatBot.jsx
│   ├── constants.js           # WhatsApp y teléfono de contacto
│   └── App.jsx
├── public/                    # Logo y fotos de trabajos
├── backend/
│   ├── main.py                # API FastAPI + cadena RAG
│   ├── conocimiento.txt       # Base de conocimiento del negocio (edítala aquí)
│   ├── requirements.txt
│   └── Dockerfile
├── assets/                    # Capturas para este README
├── Dockerfile.frontend        # Build de Vite servida con Nginx
├── nginx.conf
└── package.json
```

## Autor

**Marcos Carbajo Echalecu**

- LinkedIn: [marcos-carbajo](https://www.linkedin.com/in/marcos-carbajo)
- Portfolio: [marcoscarbajoechalecu.github.io/Portfolio](https://marcoscarbajoechalecu.github.io/Portfolio/)

## Licencia

No se especifica licencia: el repositorio no tiene fichero `LICENSE`.
