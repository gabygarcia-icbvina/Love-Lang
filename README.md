# 💬 Love Language

Escribe un mensaje y míralo traducirse en tiempo real a 11 idiomas, con una animación fluida cada vez que el texto cambia de idioma.

---

## ✨ Características

- Traducción automática a 11 idiomas usando la [MyMemory API](https://mymemory.translated.net/) (gratuita, sin API key)
- Ciclo automático cada 2.8 segundos entre idiomas
- Animación `slideUp` con blur en el `h2` al cambiar de idioma
- Badge animado con la bandera y nombre del idioma actual
- Avance manual con la barra espaciadora o el botón "Siguiente →"
- Preview en vivo mientras escribes
- Spinner de carga mientras se obtienen las traducciones

## 🌍 Idiomas soportados

| Bandera | Idioma    |
|---------|-----------|
| 🇨🇱      | Español   |
| 🇬🇧      | Inglés    |
| 🇫🇷      | Francés   |
| 🇩🇪      | Alemán    |
| 🇮🇹      | Italiano  |
| 🇧🇷      | Portugués |
| 🇯🇵      | Japonés   |
| 🇰🇷      | Coreano   |
| 🇨🇳      | Chino     |
| 🇷🇺      | Ruso      |
| 🇸🇦      | Árabe     |

---

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/love-language.git
cd love-language

# Instalar dependencias
npm install

# Iniciar el servidor de desarrollo
npm run dev
```

Luego abre [http://localhost:4321](http://localhost:4321) en tu navegador.

---

## 🛠️ Stack

- [Astro](https://astro.build/) — framework principal
- [Tailwind CSS](https://tailwindcss.com/) — estilos utilitarios
- [MyMemory API](https://mymemory.translated.net/doc/spec.php) — traducción gratuita sin API key

---

## 📁 Estructura relevante

```
src/
├── layouts/
│   └── Layout.astro       # Layout base
└── pages/
    └── index.astro        # Página principal (toda la lógica aquí)
```

---

## ⚙️ Cómo funciona

1. El usuario escribe un mensaje en el input.
2. Al pulsar **Reproducir**, se llaman los 11 endpoints de MyMemory en paralelo con `Promise.all`.
3. Las traducciones se cachean en memoria para no repetir requests.
4. Cada 2.8 segundos se actualiza el `h2` con la siguiente traducción.
5. Al cambiar el texto, se elimina y re-añade la clase `.animating` con un reflow forzado (`void el.offsetWidth`) para reiniciar el keyframe CSS.

```js
// Truco para reiniciar la animación CSS cada vez
el.classList.remove('animating');
void el.offsetWidth;   // fuerza reflow
el.classList.add('animating');
```

---

## 🎨 Personalización

**Cambiar la velocidad del ciclo** — en `index.astro`, busca:
```js
intervalId = setInterval(nextLang, 2800);
```
Modifica `2800` (milisegundos) al valor que prefieras.

**Añadir más idiomas** — en el frontmatter de `index.astro`, añade una entrada al array `LANGS`:
```js
{ code: 'hi', label: 'Hindi', flag: '🇮🇳' },
```
Los códigos siguen el estándar ISO 639-1.

**Cambiar la animación** — edita el keyframe `@keyframes slideUp` en el bloque `<style>`.

---

## 📋 Límites de la API

MyMemory permite **5,000 caracteres por día** de forma anónima. Si registras un email gratuito en su sitio y lo pasas como parámetro, el límite sube a **50,000 caracteres/día**:

```js
const url = `https://api.mymemory.translated.net/get?q=${encodeURIComponent(text)}&langpair=es|${lang.code}&de=tu@email.com`;
```

---

## 📄 Licencia

MIT