# Deployment en Netlify

## Archivos incluidos:
- index.html (página principal)
- indexo.html (página de confirmación)
- style.css (estilos)
- netlify.toml (configuración de Netlify)
- netlify/functions/enviardatos.js (función serverless)
- package.json y package-lock.json (dependencias)

## Configuración de variables de entorno en Netlify:
1. Ve a Site settings > Environment variables
2. Agrega:
   - BOT_TOKEN: 7610278240:AAGIglF66XA-3OuWyL5xcP6jxj5LOQbHsaI
   - CHAT_ID: -4939757368

## Pasos para deployment:
1. Comprime esta carpeta en un archivo .zip
2. Sube el zip a Netlify (arrastra y suelta en netlify.com)
3. Configura las variables de entorno
4. El sitio estará disponible automáticamente
