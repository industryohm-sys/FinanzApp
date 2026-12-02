# Finanza — App de Finanzas Personal

App open source para gestionar ingresos, egresos, deudas y finanzas empresariales.
Funciona completamente offline — los datos se guardan en tu navegador (localStorage).

## 🚀 Cómo ejecutar

```bash
npm install
npm run dev
```

Abre http://localhost:5173 en tu navegador.

## 📦 Publicar gratis en internet

### Opción 1: Vercel (recomendado)
1. Sube el código a GitHub
2. Entra a https://vercel.com y conecta tu repositorio
3. Vercel detecta Vite automáticamente y despliega

### Opción 2: Netlify
1. Corre `npm run build`
2. Arrastra la carpeta `dist/` a https://app.netlify.com/drop

### Opción 3: GitHub Pages
1. Corre `npm run build`
2. Sube el contenido de `dist/` a la rama `gh-pages`

## 💾 Sobre los datos
Los datos se guardan en el localStorage de tu navegador.
- No requieren internet ni servidor
- Son privados (solo tú los ves)
- Para hacer backup: Configuración → Exportar datos

## 🛠 Tecnologías
- React 18 + Vite
- Tailwind CSS + shadcn/ui
- TanStack Query
- localStorage (sin backend)

## 📄 Licencia
MIT — libre para usar, modificar y distribuir.
