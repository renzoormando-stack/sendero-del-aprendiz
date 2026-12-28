# Naruto: Uzumaki Chronicles — aventura web

Recreación fan made de acción y aventura para navegador, con una campaña de 25 misiones, combate 3D contra grupos, encargos, aliados, chakra, clones, inventario y campamento. Las misiones y los personajes principales siguen la etapa original de Naruto; los modelos 3D incluidos son recursos CC0 y el código del juego es propio.

## Contenido jugable

- Aldea de la Hoja explorable con sala del Hokage, encargos, campamento y salida a misión.
- Campaña de 25 misiones, desde *Delivery Service* y *Shop Assistant* hasta *Mass Disappearances* y *Final Battle*.
- Objetivos de combate, búsqueda, escolta y duelo; los encargos se desbloquean a medida que se completan.
- Cámara fija en tercera persona y movimiento relativo a cámara, con aceleración, carrera y animaciones articuladas de locomoción/ataque.
- Combate con combo, golpe fuerte, kunai, sustitución, golpe de chakra, hasta cuatro clones de ataque y apoyo de aliado.
- Selección de Sasuke, Sakura, Shikamaru o Choji; Sakura usa un modelo femenino riggeado y los aliados cambian sus paletas y técnicas.
- Escoltas con caravana móvil, integridad visible y enemigos que preparan sus golpes antes de atacar.
- Mejoras, compra de kunai, descanso y progreso guardados en el navegador.
- Controles de teclado y botones táctiles.

## Ejecutar

Abrí [la versión en la nube](https://renzoormando-stack.github.io/sendero-del-aprendiz/) en Chrome, Edge o Firefox con aceleración gráfica. La versión local necesita servirse por HTTP (los módulos del motor 3D no se cargan correctamente desde `file://`): desde esta carpeta ejecutá `python -m http.server 8000` y visitá `http://localhost:8000`. No requiere proceso de compilación: `index.html` carga `game3d.js` y Three.js desde jsDelivr.

## Publicación

El workflow de GitHub Pages publica automáticamente el sitio cuando se actualiza la rama `main`. No hay proceso de compilación: publica la carpeta raíz tal como está.

El juego actual es de un jugador y no requiere un servidor de partidas. No tiene multijugador en tiempo real.

## Controles

- En los menús: Tab para recorrer botones y Enter para confirmar
- W/S: avanzar y retroceder respecto de la cámara; A/D: desplazarse a izquierda y derecha, siempre siguiendo la orientación actual de la cámara
- Las acciones principales quedan en el bloque de seis teclas: I/O/P en la fila superior y J/K/L debajo
- Flechas: mover en esas mismas direcciones
- Shift: correr
- J: golpe rápido; pulsaciones seguidas encadenan el combo
- K: golpe fuerte
- L: pedir apoyo del aliado
- Mantener I y soltar: cargar chakra y ejecutar la técnica
- O: lanzar kunai
- Mantener P y soltar: cargar chakra y coordinar clones de ataque; si ya controlás al aliado, ejecuta su técnica de apoyo
- C: lanzar rápidamente clones coordinados
- Espacio o X: esquivar
- Q: cambiar entre Naruto y el aliado
- E: interactuar en la aldea, recoger paquetes y regresar tras el objetivo
- Escape: abrir campamento

## Referencias de diseño

El manual describe la pantalla de la Aldea de la Hoja, la sala del Hokage, mapa con encuentros aleatorios, campamento, selección de equipo, misiones por rango, Virtud y técnicas cargadas de chakra. La versión web reinterpreta esos sistemas y los adapta a controles de teclado y pantalla táctil.

- [Manual: mapa y campamento](https://www.gamingalexandria.com/ps2/Naruto%20Uzumaki%20Chronicles/Naruto%20Uzumaki%20Chronicles%20-%20Manual.pdf#page=10)
- [Manual: controles y técnicas](https://www.gamingalexandria.com/ps2/Naruto%20Uzumaki%20Chronicles/Naruto%20Uzumaki%20Chronicles%20-%20Manual.pdf#page=9)
- [Manual: fichas de habilidades](https://www.gamingalexandria.com/ps2/Naruto%20Uzumaki%20Chronicles/Naruto%20Uzumaki%20Chronicles%20-%20Manual.pdf#page=14)

Los recursos de personaje y árboles se acreditan en [ASSET_CREDITS.md](assets/licenses/ASSET_CREDITS.md).
