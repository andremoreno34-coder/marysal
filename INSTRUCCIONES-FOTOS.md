# 📸 INSTRUCCIONES PARA AGREGAR FOTOS
## Restaurante Mar Y Sal - Guía Paso a Paso

---

## 🗂️ ESTRUCTURA DE CARPETAS

Crea esta estructura junto al archivo `mar-y-sal-completo.html`:

```
📁 tu-carpeta/
├── 📄 mar-y-sal-completo.html
└── 📁 images/
    ├── 🖼️ hamburguesa.jpg
    ├── 🖼️ patatas-bravas.jpg
    ├── 🖼️ pulpo.jpg
    ├── 🖼️ sepia.jpg
    ├── 🖼️ tiras-pollo.jpg
    └── 🖼️ burrata.jpg
```

---

## 📥 PASO 1: DESCARGAR LAS FOTOS DE GOOGLE MAPS

### Desde tu móvil o PC:

1. Abre Google Maps → Busca **"Restaurante Mar Y Sal Madrid"**
2. Ve a la pestaña **"Menú"** o **"Fotos"**
3. Busca la sección **"Highlights"** (donde están las fotos destacadas)
4. Haz clic en cada foto que quieras descargar
5. **Click derecho** → **"Guardar imagen como..."**
6. Guárdalas con estos nombres EXACTOS:

---

## 📝 NOMBRES DE ARCHIVOS (IMPORTANTE - COPIAR EXACTAMENTE)

Descarga y renombra las fotos con estos nombres:

| Foto del Plato | Nombre del Archivo | 
|----------------|-------------------|
| Hamburguesa XXL | `hamburguesa.jpg` |
| Patatas Bravas | `patatas-bravas.jpg` |
| Ración de Pulpo | `pulpo.jpg` |
| Sepia/Chipirones | `sepia.jpg` |
| Tiras de Pollo | `tiras-pollo.jpg` |
| Burrata | `burrata.jpg` |

⚠️ **IMPORTANTE**: 
- Los nombres deben ser EXACTOS (minúsculas, guiones, sin espacios)
- Formato: `.jpg` o `.jpeg` (ambos funcionan)
- Si tienes otras fotos, puedes usarlas con los mismos nombres

---

## 📂 PASO 2: ORGANIZAR LOS ARCHIVOS

1. **Crea una carpeta** llamada `images` (todo en minúsculas, sin espacios)
2. **Mueve todas las fotos** dentro de la carpeta `images/`
3. **Verifica** que la estructura quede así:

```
📁 Carpeta principal/
├── mar-y-sal-completo.html  ← El archivo web
└── 📁 images/
    ├── hamburguesa.jpg
    ├── patatas-bravas.jpg
    ├── pulpo.jpg
    ├── sepia.jpg
    ├── tiras-pollo.jpg
    └── burrata.jpg
```

---

## 🖼️ PASO 3: OPTIMIZAR LAS FOTOS (OPCIONAL PERO RECOMENDADO)

Para que la web cargue más rápido:

### Opción A - Online (Fácil):
1. Ve a https://tinypng.com
2. Arrastra tus fotos
3. Descarga las versiones optimizadas
4. Reemplázalas en la carpeta `images/`

### Opción B - Con tu móvil:
1. Abre cada foto en la galería
2. Redimensiona a máximo **1200px de ancho**
3. Guárdala con el mismo nombre

---

## ✅ PASO 4: PROBAR LA PÁGINA

1. **Abre el archivo** `mar-y-sal-completo.html` con tu navegador
   - Doble click en el archivo
   - O click derecho → "Abrir con" → Chrome/Firefox/Safari

2. **Verifica que las fotos aparezcan**
   - Si ves las fotos → ¡Perfecto! ✅
   - Si ves emojis (🍔🐙) → Las fotos no se encontraron ❌

---

## 🔧 SOLUCIÓN DE PROBLEMAS

### ❌ Problema: No se ven las fotos (aparecen emojis)

**Posibles causas y soluciones:**

1. **Nombres de archivo incorrectos**
   - ✅ Correcto: `hamburguesa.jpg`
   - ❌ Incorrecto: `Hamburguesa.JPG`, `hamburguesa.jpeg`, `hamburguesa XXL.jpg`
   - **Solución**: Renombra exactamente como aparece arriba

2. **Carpeta en lugar incorrecto**
   - ✅ Correcto: `images/hamburguesa.jpg`
   - ❌ Incorrecto: `fotos/hamburguesa.jpg`, `hamburguesa.jpg` (sin carpeta)
   - **Solución**: Crea carpeta `images/` junto al HTML

3. **Mayúsculas en la extensión**
   - ✅ Correcto: `.jpg` o `.jpeg`
   - ❌ Incorrecto: `.JPG`, `.JPEG`
   - **Solución**: Renombra en minúsculas

---

## 🎨 CÓMO CAMBIAR UNA FOTO DESPUÉS

1. Ve a la carpeta `images/`
2. Elimina la foto que quieres cambiar (ej: `hamburguesa.jpg`)
3. Guarda la nueva foto **con el mismo nombre**
4. Refresca la página web (F5)

---

## 📱 BONUS: AGREGAR MÁS PLATOS

Si quieres agregar más fotos de platos:

1. Abre el archivo `mar-y-sal-completo.html` con un editor de texto
2. Busca la sección `<!-- Menu Gallery with Images -->`
3. Copia este bloque y modifícalo:

```html
<div class="menu-photo-card">
    <div class="menu-photo">
        <img src="images/tu-plato.jpg" alt="Nombre del Plato" 
             onerror="this.style.display='none'; this.parentElement.innerHTML='<div class=\'photo-placeholder\' style=\'background: linear-gradient(135deg, var(--gold) 0%, var(--terracotta) 100%);\'><span style=\'font-size: 4rem;\'>🍝</span></div>'">
    </div>
    <div class="menu-photo-info">
        <span class="menu-category">Categoría</span>
        <h3>Nombre del Plato</h3>
        <p>Descripción del plato...</p>
    </div>
</div>
```

4. Cambia:
   - `tu-plato.jpg` → nombre de tu foto
   - `Nombre del Plato` → título
   - `Categoría` → tipo de plato
   - `Descripción` → detalles

---

## 🚀 SUBIR A INTERNET (PRÓXIMO PASO)

Una vez que tengas todo funcionando localmente, puedes subirlo gratis a:

- **Netlify**: https://netlify.com (Recomendado - 1 minuto)
- **GitHub Pages**: https://pages.github.com
- **Vercel**: https://vercel.com

**Proceso en Netlify (30 segundos):**
1. Arrastra toda tu carpeta a netlify.com/drop
2. ¡Listo! Te dan una URL gratis

---

## 📞 NECESITAS AYUDA?

Si algo no funciona:
1. Verifica los nombres de archivo (deben ser EXACTOS)
2. Asegúrate de que la carpeta se llame `images` (minúsculas)
3. Abre el navegador en modo privado y prueba de nuevo

---

**¡Todo listo! 🎉**
Una vez que agregues las fotos, tendrás una página web profesional completamente funcional.
