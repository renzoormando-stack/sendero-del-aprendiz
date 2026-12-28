# El sendero del aprendiz

Juego original de acción ninja 3D para navegador, tomando como referencia algunos sistemas generales de los juegos de aventura de PS2: misiones por encargo, combate contra varios rivales, chakra, objetos, apoyo aliado y preparación en campamento. Usa personajes, nombres, mundo, historia, escenarios y arte originales; no incluye material de Naruto.

## Contenido jugable

- Aldea explorable con tablón de encargos, campamento y arco de salida.
- Tres encargos con objetivos distintos: despejar una ruta, recuperar paquetes mientras se derrota a los guardias y vencer a un duelista.
- Cámara en tercera persona, escenario 3D con sombras, modelos low-poly articulados y animación de carrera/ataques.
- Combate con combo de tres golpes, golpe fuerte, kunai, sustitución, técnica de chakra cargada y apoyo de compañera.
- Fichas de mejora compradas con Virtud y progreso guardado en el navegador.
- Controles de teclado y botones táctiles.

## Ejecutar

Abrí [la versión en la nube](https://renzoormando-stack.github.io/sendero-del-aprendiz/) en Chrome, Edge o Firefox con aceleración gráfica. La versión local necesita servirse por HTTP (los módulos del motor 3D no se cargan correctamente desde `file://`): desde esta carpeta ejecutá `python -m http.server 8000` y visitá `http://localhost:8000`. No requiere proceso de compilación: `index.html` carga `game3d.js` y Three.js desde jsDelivr.

## Publicación

El workflow de GitHub Pages publica automáticamente el sitio cuando se actualiza la rama `main`. No hay proceso de compilación: publica la carpeta raíz tal como está.

El juego actual es de un jugador y no requiere un servidor de partidas. No tiene multijugador en tiempo real.

## Controles

- WASD o flechas: moverse
- Shift: correr
- J: golpe rápido; pulsaciones seguidas encadenan el combo
- U: golpe fuerte
- K: lanzar kunai
- Mantener I y soltar: cargar chakra y ejecutar la técnica
- Espacio o X: esquivar
- L: pedir apoyo de la compañera
- E: interactuar en la aldea, recoger paquetes y regresar tras el objetivo
- Escape: abrir campamento

## Referencia de diseño

El manual de *Naruto: Uzumaki Chronicles* describe la selección de encargos y el campamento en el mapa, además de sistemas de chakra/técnicas, objetos, apoyo y placas de habilidades. Esta demo toma esos tipos de sistemas como inspiración general y los adapta a un universo original.

- [Manual: mapa y campamento](https://www.gamingalexandria.com/ps2/Naruto%20Uzumaki%20Chronicles/Naruto%20Uzumaki%20Chronicles%20-%20Manual.pdf#page=10)
- [Manual: controles y técnicas](https://www.gamingalexandria.com/ps2/Naruto%20Uzumaki%20Chronicles/Naruto%20Uzumaki%20Chronicles%20-%20Manual.pdf#page=9)
- [Manual: fichas de habilidades](https://www.gamingalexandria.com/ps2/Naruto%20Uzumaki%20Chronicles/Naruto%20Uzumaki%20Chronicles%20-%20Manual.pdf#page=14)
