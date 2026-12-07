# Juego Animado en HTML5 Canvas — INF661

Videojuego 2D tipo *endless runner* desarrollado en **Adobe Animate (HTML5 Canvas / CreateJS)** para el Trabajo Final de **INF661 – Programación y Animación Digital (UATF)**.

## Estructura del proyecto

- `proyecto.fla` *(reemplazar con el nombre exacto de tu archivo)*: Archivo fuente editable de Adobe Animate con todos los símbolos, capas y fotogramas.
- `index.html` *(o nombre del HTML exportado)*: Documento principal para ejecutar el juego en el navegador.
- `index.js` *(o JS exportado)*: Código compilado por Adobe Animate con los gráficos vectoriales, líneas de tiempo y lógica integrada.
- `sounds/`: Recursos de audio utilizados en cada pantalla (`inicio.mp3`, `juego.mp3`, `final.mp3`).

## Arquitectura y flujo del juego

La lógica principal está organizada en tres estados dentro de la línea de tiempo principal (`root`), mientras que los símbolos internos mantienen sus propios fotogramas detenidos mediante `this.stop()` y se sincronizan dinámicamente desde el código:

1. **Pantalla `inicio`:**
   - Reproduce la música de menú (`sounds/inicio.mp3`) en bucle continuo.
   - Gestiona la interacción del botón `btnJugar` para iniciar la partida.
2. **Pantalla `juego`:**
   - Reproduce `sounds/juego.mp3` en bucle continuo.
   - Ejecuta el bucle principal (`createjs.Ticker` / `tick`), físicas de salto (`Space` o clic izquierdo), desplazamiento infinito del suelo, generación aleatoria de obstáculos (`tronco`, `piedra`, `ruina`), recuperación de vidas (`itemVida`), incremento progresivo de velocidad, conteo de puntaje (`txtScore`) y transición progresiva día/noche cada 300 puntos.
   - Al perder los 3 corazones (`cora1`, `cora2`, `cora3`), limpia los eventos activos, guarda `root.puntajeFinal` y redirige a `final`.
3. **Pantalla `final`:**
   - Reproduce `sounds/final.mp3` en bucle continuo.
   - Muestra el puntaje obtenido en `txtScoreFinal` y permite reiniciar la partida desde cero mediante `btnReintentar`.

### Símbolos con control de fotogramas (`stop`)
- **Personaje (`mc_personaje`):** estados etiquetados (`correr`, `saltar`, `golpe`) sincronizados con la velocidad del juego.
- **Obstáculos (`obs1`, `obs2`, `obs3`):** variantes etiquetadas (`tronco`, `piedra`, `ruina`) con `stop()` interno.
- **Interfaz y vida (`cora1`–`cora3`, `itemVida`):** estados `lleno` y `vacio`.
- **Escenario (`mc_fondo` / `fondo`):** estados `dia` y `noche`.

## Cómo ejecutar el juego

> **Nota importante:** Debido a las políticas de seguridad de los navegadores modernos (CORS y carga de audio/imágenes en Canvas), se recomienda abrir el proyecto mediante un servidor local en lugar de doble clic directo al `.html`.

### Opción 1: Live Server (VS Code)
1. Abre la carpeta del proyecto en **Visual Studio Code**.
2. Haz clic derecho sobre el archivo `.html` exportado y selecciona **Open with Live Server**.

### Opción 2: Servidor local con Python
1. Abre una terminal en la carpeta raíz del proyecto.
2. Ejecuta:
   ```bash
   python -m http.server 8000