# Dibu-Duelo (GitHub Pages + Supabase Realtime)

Archivos: `index.html` (juego), `config.js` (tus datos de Supabase), `.nojekyll`.

## 1. Backend gratis (Supabase), 5 minutos
1. Crea cuenta en supabase.com y un proyecto nuevo (plan Free).
2. Project Settings > API: copia **Project URL** y la clave **anon public**.
3. Pégalas en `config.js`. No uses nunca la clave `service_role`. La anon es pública por diseño.
4. No hace falta crear tablas ni SQL: el juego usa solo *Realtime Broadcast*, que viene activo.

## 2. Publicar en GitHub Pages
1. Repo nuevo en GitHub, sube los 3 archivos a la raíz.
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
3. En un minuto tienes `https://TU-USUARIO.github.io/TU-REPO/`. Ese enlace es el que pasas.

## Cómo funciona la red
El anfitrión (quien abre la sala) guarda el estado y manda a todos fases, dibujos y combates por un canal `dd-CODIGO`.
Los clientes solo envían su unión y sus dibujos. Cada combate se simula igual en todos los navegadores desde una semilla.

## Límites y riesgos (verifica en supabase.com/pricing)
- El plan Free limita conexiones y mensajes al mes; para 4-8 amigos sobra, pero comprueba los números actuales.
- Supabase pausa proyectos Free tras una semana sin uso: hay que reactivarlo desde el panel.
- Si el anfitrión cierra la pestaña, la partida se pierde (el estado vive en su navegador). Un jugador que se desconecta vuelve entrando con el mismo código.
- Sin cuentas ni servidor propio, un jugador con conocimientos podría mandar mensajes falsos. Vale para amigos, no para público abierto.
- `index.html` carga supabase-js desde jsDelivr (versión fija). Si quieres cero CDN, descarga ese archivo y cámbialo por uno local.

## Sin probar
No se ha probado con conexiones reales ni con varios jugadores. Pendiente: partida real de 4 personas, reconexión y táctil.
