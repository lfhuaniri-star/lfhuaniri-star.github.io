# Desafío 1 — Del relato a una experiencia audiovisual y digital
### Mención: Desarrollo de Software

Proyecto para el Taller de Proyectos — Carrera de Informática.
Relato base: "Cómo saber si habrá granizo, helada o lluvia en el cerro Huayna Kallami"
(Pucarani, 2006, narrado por Emilio Kapkique).

## Estructura del proyecto

```
proyecto-desafio1/
├── index.html                     Página principal (todo el proyecto en una sola página)
├── css/
│   └── style.css                  Estilos del sitio
├── js/
│   └── main.js                    Navegación e interacciones simples
├── assets/
│   ├── images/
│   │   ├── storyboard/            Imágenes de las 12 escenas (escena-01.jpg ... escena-12.jpg)
│   │   ├── mockup/                Capturas de las 3 pantallas de la app (pantalla-1.png, pantalla-2.png, pantalla-3.png)
│   │   └── creditos/              Imágenes de la evidencia de uso de IA (prompt-inicial.jpg, resultado-inicial.jpg, prompt-corregido.jpg, resultado-final.jpg)
└── README.md                      Este archivo
```

## Qué archivos te faltan generar y colocar

1. **Video final** — no lo subas directo al repositorio (los archivos de video pesan mucho para GitHub).
   Sube tu MP4 a YouTube (como "No listado" si no quieres que sea público en el buscador) o a Google Drive,
   y pega el enlace/embed en `index.html` donde dice `<!-- AQUÍ VA EL VIDEO -->`.

2. **12 imágenes del storyboard** — guárdalas en `assets/images/storyboard/` con el nombre
   `escena-01.jpg` hasta `escena-12.jpg` (mismo orden del guion).

3. **3 capturas del mockup** — guárdalas en `assets/images/mockup/` como
   `pantalla-1.png`, `pantalla-2.png`, `pantalla-3.png`.

4. **4 capturas de evidencia de IA** (prompt inicial, resultado inicial con error, prompt corregido,
   resultado mejorado) — guárdalas en `assets/images/creditos/`.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `desafio1-jallu-alerta`).
2. Sube todo el contenido de esta carpeta a la raíz del repositorio.
3. Ve a **Settings → Pages** en tu repositorio.
4. En "Source" selecciona la rama `main` y la carpeta `/root`, luego guarda.
5. Espera 1-2 minutos: GitHub te dará un enlace público con el formato
   `https://tu-usuario.github.io/desafio1-jallu-alerta/`
6. Ese es el enlace que debes entregar.

## Checklist final antes de entregar

- [ ] Video ≤ 2 minutos embebido o enlazado en la página
- [ ] Guion y storyboard visibles (12 escenas)
- [ ] Camino del Héroe aplicado
- [ ] Mockup de 3 pantallas visible
- [ ] Explicación Usuario → Entrada → Proceso → Resultado
- [ ] Evidencia de uso de IA (prompt, error, corrección, resultado)
- [ ] Créditos del relato, tuyos, herramientas y recursos
- [ ] Enlace público probado en ventana de incógnito
