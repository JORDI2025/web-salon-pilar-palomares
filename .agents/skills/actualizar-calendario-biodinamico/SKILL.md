---
name: actualizar-calendario-biodinamico
description: Flujo estándar automatizado (sin fricción) para actualizar el Calendario Lunar y Biodinámico mensual en la web de Salón Pilar Palomares (React + Vite + SSG + Vercel). Incluye rutas exactas del entorno Windows/Google Drive, extracción de fechas desde láminas 9:16 y PDF oficial de Secretos del Agua, conversión a WebP con ffmpeg, actualización multilenguaje (ES/EN/DE/FR), compilación segura en disco local NTFS, commit/push y verificación HTTP en producción.
---

# Skill Maestra: Actualización Mensual del Calendario Biodinámico
**Salón Pilar Palomares · Peluquería y Estética Orgánica**

Esta skill define el procedimiento exacto, repetitivo y autónomo para actualizar cada mes la página **Calendario Biodinámico** (`/calendario-biodinamico`) en cuanto el usuario entregue los archivos del mes (por chat o en carpeta).

> **Modo de ejecución autónomo**: Cuando el usuario pase los materiales del mes y pida actualizar el calendario, ejecutar todos los pasos de principio a fin sin pedir confirmaciones intermedias, salvo que falte información crítica imposible de deducir (por ejemplo, si no se entregan archivos ni fechas).

---

## 1. Mapa del Entorno y Reglas Críticas (Windows + Google Drive)

- **Repositorio activo**: `g:\Mi unidad\PELU\06_Desarrollo_Web\Backups_Web\web-salon-pilar-palomares`
- **Remoto GitHub / Despliegue**: `https://github.com/JORDI2025/web-salon-pilar-palomares.git` (rama `main` → auto-deploy en **Vercel**).
- **URL en producción**: `https://salonpilarpalomares.com/calendario-biodinamico`

### Reglas técnicas aprendidas (evitar errores repetidos)
1. **Acceso a `G:\Mi unidad`**: En Windows, el sandbox estándar suele dar *Access denied* en `G:\`. Ejecutar los comandos sobre el repositorio con `BypassSandbox: true`.
2. **NUNCA ejecutar `npm install` / `npm ci` dentro de `G:\Mi unidad`**: La unidad virtual de Google Drive corrompe o deja a `0 bytes` archivos pequeños (como `vite.js` o `package.json`) al descomprimir `node_modules`.
   - Si existe una carpeta `node_modules` corrupta en el repo de `G:\`, eliminarla (`node_modules` está en `.gitignore`).
   - **Compilar siempre en una carpeta temporal local en `C:\`** (disco NTFS real), verificar allí `eslint` + `npm run build` y copiar el `dist/` resultante de vuelta al repo.
3. **Conversión a WebP con `ffmpeg` (no Python `PIL`)**: En este equipo Python no tiene `Pillow` instalado. Usar **`ffmpeg`** (disponible globalmente en PATH):
   ```powershell
   ffmpeg -y -loglevel error -i "<origen.jpg>" -c:v libwebp -quality 90 "<destino.webp>"
   ```
4. **Bloqueo `.git/index.lock` heredado**: Si `git add` o `git commit` falla por `.git/index.lock` existente, comprobar con `Get-Process git` que no haya ningún Git activo y borrar `.git/index.lock` antes de continuar.

---

## 2. Materiales del Mes y Extracción de Datos

Cada mes el cliente entrega (habitualmente subidos en el chat, en `.user_uploaded/` o en `CALENDARIO [MES]/`):

### A. PDF Oficial de Secretos del Agua (`[MES_NUM]_CB_[MES]-[AÑO]_LOW.pdf`)
- **Página 1**: Tabla diaria del mes con:
  - **Luna ascendente** y **Luna descendente** (columna central).
  - **Influencia en el cabello** (4 barras de color: marrón oscuro = reforzar/caída, marrón medio = crecimiento rápido, rosa pálido = potenciar rizo, ocre = cerrar puntas).
  - **Influencia en el color** (3 barras de color: verde = luminosidad/reflejos, azul celeste = durabilidad/fijación, azul violeta = tonos intensos).
  - **Influencia en la piel** (barra rosa/magenta = **Depilación para retrasar el crecimiento del vello**).
- **Página 2**: Leyenda de tratamientos (Iluminante/Detox en ascendente mañana; Antiaging, Sensitivo, Drenante, Piernas Cansadas, Reafirmante, Tratamiento de Busto en descendente tarde-noche) y nota de días desfavorables.

> **¡MUY IMPORTANTE!**: Las láminas de Instagram/Stories (`PIEL`) suelen mostrar las ventanas de Luna Ascendente y Descendente pero **NO incluyen los días exactos de depilación**. Esas fechas exactas de depilación se leen siempre de la **columna `INFLUENCIA EN LA PIEL` (barra rosa) de la página 1 del PDF oficial**.

### B. 7 Láminas Verticales `9:16` (`576x1024` aprox.)
Identificar visualmente cada imagen subida y mapearla así:

| Rol | Archivo original en `CALENDARIO [MES]/` | Archivo WebP en `public/images/` |
|---|---|---|
| Portada con modelo | `01-portada-[mes]-[año].jpg` | `calendario-cosmos-[mes]-portada-pilar-palomares.webp` |
| Cabello (corte) | `02-cabello-[mes]-[año].jpg` | `calendario-cosmos-[mes]-cabello-pilar-palomares.webp` |
| Color | `03-color-[mes]-[año].jpg` | `calendario-cosmos-[mes]-color-pilar-palomares.webp` |
| Piel | `04-piel-[mes]-[año].jpg` | `calendario-cosmos-[mes]-piel-pilar-palomares.webp` |
| Luna Ascendente | `05-luna-ascendente-[mes]-[año].jpg` | `calendario-cosmos-[mes]-luna-ascendente-pilar-palomares.webp` |
| Luna Descendente | `06-luna-descendente-[mes]-[año].jpg` | `calendario-cosmos-[mes]-luna-descendente-pilar-palomares.webp` |
| Cierre beige (opcional) | `07-cierre-[mes]-[año].jpg` | `calendario-cosmos-[mes]-cierre-pilar-palomares.webp` |

*(Si algún mes el cliente entrega el formato antiguo con 4 fotos + 1 infograma completo cuadrado/3:4 en lugar de 7 stories 9:16, usar `calendario-cosmos-[mes]-completo-pilar-palomares.webp` y ajustar el contenedor a `aspect-[3/4]`).*

> **Plan B si el usuario aún no tiene el PDF oficial**: Generar temporalmente un PDF multipágina (`576px x 1024px`, `margin: 0`) con `chrome.exe --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf` a partir de las 7 láminas y avisar al usuario. Cuando entregue el PDF oficial, sustituirlo y añadir las fechas exactas de depilación.

---

## 3. Script PowerShell de Preparación de Activos

Ajustar `$mes`, `$mesNum`, `$año` y los IDs de `.user_uploaded` (o carpeta fuente):

```powershell
$mes = "enero"       # en minúsculas
$mesNum = "01"       # 01..12
$año = "2027"
$repo = "g:\Mi unidad\PELU\06_Desarrollo_Web\Backups_Web\web-salon-pilar-palomares"
$calDir = Join-Path $repo "CALENDARIO $($mes.ToUpper())"
$pubImg = Join-Path $repo "public\images"
New-Item -ItemType Directory -Force -Path $calDir, $pubImg | Out-Null

# 1. Copiar JPGs a CALENDARIO [MES] y convertir a WebP con ffmpeg
# $map = @( @{ src="..."; jpg="01-portada-$mes-$año.jpg"; webp="calendario-cosmos-$mes-portada-pilar-palomares.webp" }, ... )
foreach ($item in $map) {
  $inFile = Join-Path $src $item.src
  Copy-Item -Force $inFile (Join-Path $calDir $item.jpg)
  & ffmpeg -y -loglevel error -i $inFile -c:v libwebp -quality 90 (Join-Path $pubImg $item.webp)
}

# 2. Copiar PDF oficial con sus dos nombres estándar + archivo histórico
$pdfName = "${mesNum}_CB_$($mes.ToUpper())-${año}_LOW.pdf"
Copy-Item -Force $pdfSrc (Join-Path $repo "public\calendario-biodinamico-$mes-$año.pdf")
Copy-Item -Force $pdfSrc (Join-Path $repo "public\$pdfName")
Copy-Item -Force $pdfSrc (Join-Path $calDir $pdfName)

# 3. Autolimpieza del mes anterior (mantener el repo ligero y sin duplicados)
# Eliminar carpetas CALENDARIO [OTRO_MES]/, PDFs viejos en public/ y WebPs de meses pasados
Get-ChildItem $repo -Directory -Filter "CALENDARIO *" | Where-Object { $_.Name -ne "CALENDARIO $($mes.ToUpper())" } | Remove-Item -Recurse -Force
Get-ChildItem (Join-Path $repo "public") -Filter "*calendario-biodinamico-*.pdf" | Where-Object { $_.Name -ne "calendario-biodinamico-$mes-$año.pdf" } | Remove-Item -Force
Get-ChildItem (Join-Path $repo "public") -Filter "*_CB_*.pdf" | Where-Object { $_.Name -ne $pdfName } | Remove-Item -Force
Get-ChildItem (Join-Path $repo "public\images") -Filter "calendario-cosmos-*" | Where-Object { $_.Name -notlike "calendario-cosmos-$mes-*" } | Remove-Item -Force
```

---

## 4. Textos y Traducciones (`src/locales/calendario-biodinamico/`)

Actualizar los 4 archivos de idioma (`es.json`, `en.json`, `de.json`, `fr.json`) con las fechas reales leídas de las láminas y del PDF oficial.

### Esquema actual completo (con `depil` ampliado y doble tarjeta en `treat`):
```json
{
  "seo": {
    "title": "Calendario Lunar y Biodinámico [Mes] [Año]",
    "description": "Calendario biodinámico lunar para el cuidado del cabello, el color y la piel en [Mes] [Año] en Salón Pilar Palomares..."
  },
  "hero": { "...": "sin cambios mensuales" },
  "agua": { "...": "sin cambios mensuales" },
  "agosto": {
    "eyebrow": "Ciclos y Ventanas Favorables",
    "introText1": "Texto estacional adaptado al mes...",
    "introText2": "Texto de acompañamiento biodinámico...",
    "downloadBtn": "Bájate el calendario de [Mes]",
    "imgAlt1": "Calendario del Cosmos [Mes] [Año]",
    "title1": "Calendario",
    "title2": "de [Mes] [Año]",
    "introTitle1": "Título poético línea 1",
    "introTitle2": "línea 2"
  },
  "corte": {
    "desc": "...",
    "label1_2_27_29": "Del ... (cerrar puntas / sanear)",
    "d1_2_27_29": "Corte para cerrar puntas y sanear el cabello.",
    "label2_5_29_31": "Del ... (fortalecer raíz / frenar caída)",
    "d2_5_29_31": "Días recomendados para fortalecer la raíz, dar densidad y frenar la caída.",
    "label11_22": "Del ... (elasticidad / rizo)",
    "d11_22": "Momento ideal para recuperar la elasticidad y definir el rizo.",
    "label15_18": "Del ... (crecimiento rápido)",
    "d15_18": "Fase favorable para estimular un crecimiento más rápido.",
    "imgAlt": "Corte de cabello biodinámico en [Mes] [Año]",
    "title1": "El momento",
    "title2": "del corte"
  },
  "color": {
    "desc": "...",
    "label12_15": "Del ... (luminosidad / reflejos)",
    "d12_15": "Fechas ideales para potenciar la luminosidad y reavivar los reflejos.",
    "label15_18": "Del ... (tonos intensos)",
    "d15_18": "La mejor etapa para conseguir tonos más intensos y profundos.",
    "label18_20": "Del ... (fijación / duración)",
    "d18_20": "Momento óptimo para fijar el color y prolongar su duración.",
    "imgAlt": "Coloración capilar biodinámica en [Mes] [Año]",
    "title1": "Color con",
    "title2": "más vida"
  },
  "depil": {
    "desc": "...",
    "labelDepil": "Del ... (barra rosa del PDF oficial)",
    "dDepil": "Depilación consciente: días especialmente favorables para retrasar el crecimiento del vello y mantener la piel suave.",
    "labelAsc": "Del ... · Luna ascendente",
    "dAsc": "Mejor por la mañana: fase ideal para potenciar los tratamientos Iluminante y Detox.",
    "label18_20": "Del ... · Luna descendente",
    "d18_20": "Mejor por la tarde-noche: momento óptimo para Antiaging, Sensitivo, Drenante, Piernas Cansadas y Reafirmante.",
    "imgAlt": "Cuidado de la piel y depilación biodinámica en [Mes] [Año]",
    "title1": "Piel y depilación",
    "title2": "consciente"
  },
  "treat": {
    "desc": "...",
    "label2_15": "Del ... · Luna ascendente",
    "d2_15": "Mejor por la mañana: fase ideal para potenciar los tratamientos Iluminante y Detox.",
    "label18_20": "Del ... · Luna descendente",
    "d18_20": "Mejor por la tarde-noche: momento óptimo para Antiaging, Sensitivo, Drenante, Piernas Cansadas, Reafirmante y Tratamiento de Busto.",
    "label20_31": "Recomendación biodinámica",
    "d20_31": "Es preferible no realizar tratamientos invasivos en días desfavorables (nodos lunares, perigeos, apogeos o eclipses).",
    "imgAlt": "Luna Ascendente y Luna Descendente: tratamientos biodinámicos en [Mes] [Año]",
    "imgAltAsc": "Luna Ascendente: tratamientos Iluminante y Detox en [Mes] [Año]",
    "imgAltDesc": "Luna Descendente: tratamientos Antiaging, Sensitivo, Drenante, Piernas Cansadas, Reafirmante y Busto en [Mes] [Año]",
    "title1": "Tratamientos",
    "title2": "faciales y corporales"
  }
}
```

Validar siempre los 4 JSON antes de compilar:
```powershell
python -c "import json, glob; files = glob.glob(r'g:\Mi unidad\PELU\06_Desarrollo_Web\Backups_Web\web-salon-pilar-palomares\src\locales\calendario-biodinamico\*.json'); [json.load(open(f, encoding='utf-8')) for f in files]; print('JSON OK:', len(files))"
```

---

## 5. Componente React (`src/pages/CalendarioBiodinamico.jsx`)

Actualizar en [CalendarioBiodinamico.jsx](file:///g:/Mi%20unidad/PELU/06_Desarrollo_Web/Backups_Web/web-salon-pilar-palomares/src/pages/CalendarioBiodinamico.jsx):
1. `<SEO>`: `keywords` y `schemaData.name` / `schemaData.description` con `[Mes] [Año]`.
2. ID/clases de sección y GSAP (`#[mes]-details`, `.[mes]-container`, `.[mes]-section-reveal`).
3. Botón de descarga del PDF:
   - `href="/calendario-biodinamico-[mes]-[año].pdf"`
   - `download="[MES_NUM]_CB_[MES]-[AÑO]_LOW.pdf"`
4. Contenedores de imagen:
   - Para láminas verticales `9:16` con texto impreso: mantener **`aspect-[9/16]`** y `max-w-sm mx-auto` para evitar que `object-cover` recorte títulos o logotipos.
   - Rutas:
     - `/images/calendario-cosmos-[mes]-portada-pilar-palomares.webp`
     - `/images/calendario-cosmos-[mes]-cabello-pilar-palomares.webp`
     - `/images/calendario-cosmos-[mes]-color-pilar-palomares.webp`
     - `/images/calendario-cosmos-[mes]-piel-pilar-palomares.webp`
     - `/images/calendario-cosmos-[mes]-luna-ascendente-pilar-palomares.webp`
     - `/images/calendario-cosmos-[mes]-luna-descendente-pilar-palomares.webp`
5. Sección `03 · Piel y depilación`: renderiza `depil.labelDepil`, `depil.labelAsc` y `depil.label18_20`.
6. Sección `04 · Tratamientos`: grid de 2 columnas (`grid-cols-1 sm:grid-cols-2 gap-6`) mostrando ambas tarjetas (`luna-ascendente` y `luna-descendente`).

---

## 6. Compilación Segura en Disco Local (NTFS) + Verificación SSG

Ejecutar siempre en una carpeta temporal en `C:\` (por ejemplo `$env:TEMP\pilar-build`) para evitar corrupción de `node_modules` en Google Drive:

```powershell
$srcRepo = "g:\Mi unidad\PELU\06_Desarrollo_Web\Backups_Web\web-salon-pilar-palomares"
$tmp = Join-Path $env:TEMP "pilar-build"
Remove-Item -Recurse -Force $tmp -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force -Path $tmp | Out-Null

foreach ($f in @("index.html","package.json","package-lock.json","postcss.config.js","tailwind.config.js","vite.config.js","eslint.config.js")) {
  Copy-Item -Force (Join-Path $srcRepo $f) $tmp
}
foreach ($d in @("src","public","scripts")) {
  Copy-Item -Recurse -Force (Join-Path $srcRepo $d) $tmp
}

Set-Location $tmp
npm ci --silent
npx eslint src/pages/CalendarioBiodinamico.jsx
npm run build
```

Después de `npm run build` (`vite build && node scripts/prerender.js && node scripts/compress.js`):
1. Comprobar que los 4 HTML pre-renderizados (`calendario-biodinamico\index.html`, `en\...`, `de\...`, `fr\...`) contienen el nuevo mes y el nuevo PDF, y **ninguna referencia al mes anterior**.
2. Sincronizar `dist/` de vuelta a `$srcRepo\dist` y limpiar `$tmp`.

---

## 7. Commit, Push y Verificación en Producción (Vercel)

1. Si existe un `.git/index.lock` obsoleto de copias de Drive (y `Get-Process git` está vacío), eliminarlo.
2. Subir únicamente los cambios del calendario (sin arrastrar archivos no relacionados sin trackear):
   ```powershell
   Set-Location "g:\Mi unidad\PELU\06_Desarrollo_Web\Backups_Web\web-salon-pilar-palomares"
   git add "CALENDARIO [MES]/" src/ public/
   git commit -m "feat(calendario): actualizar a [Mes] [Año] con imagenes y PDF oficial"
   git push origin main
   ```
3. Esperar ~35 segundos para el despliegue automático en Vercel y verificar por HTTP (`BypassSandbox: true`):
   - `https://salonpilarpalomares.com/calendario-biodinamico` → `200 OK`
   - `https://salonpilarpalomares.com/calendario-biodinamico-[mes]-[año].pdf` → `200 OK` y `Content-Length` coincidente con el PDF oficial.
   - `https://salonpilarpalomares.com/images/calendario-cosmos-[mes]-portada-pilar-palomares.webp` → `200 OK`
   - El chunk JS de `CalendarioBiodinamico-*.js` referenciado por `assets/index-*.js` contiene los textos y fechas del mes nuevo (y no los del mes anterior).
