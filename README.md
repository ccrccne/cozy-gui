<p align="center"><img src="publicar/avatar.png" width="96" alt="Icono de Cozy GUI"></p>

# Cozy GUI

Un paquete de texturas para Minecraft que cambia el gris de los menús por colores de cielo. Ahora en **18 temas**, cada uno con un dibujito en el fondo de los menús. Los bloques y los objetos se quedan igual.

![Las variantes](images/variantes.png)

## Qué cambia
- **Inventarios y contenedores**: el tuyo, cofres, hornos, mesas, yunque, aldeanos y demás. Se conserva el relieve; solo cambian los colores.
- **Botones y menús**, con un fondo decorado según el tema (estrellas, corazones, flores, hojas, nubes, burbujas…).
- **Barra rápida** del color del tema y **casilla seleccionada** en un color de acento.

## Los temas
| Colección | Temas |
|---|---|
| Pastel Dreams | Sky Blue, Cotton Candy, Lavender Dream, Mint Breeze, Honey Butter, Cloud Nine, Ocean Bubbles |
| Celestial | Starry Night, Moondust, Pink Galaxy, Aurora |
| Fantasy | Mermaid Opal, Candy Rainbow, Cherry Blossom |
| Minimal Elegance | Rose Pearl, Latte |
| Golden Hour | Peach Sunset, First Light |

Los temas oscuros se publican aparte como **Cozy GUI Dark** (18 temas, colección Cozy Nights), generados con los mismos scripts.

## Instalación
Cada tema es un archivo .zip aparte. Puedes bajar uno solo o todos los que quieras y elegir cuál usar dentro del juego.

### 1. Descargar los temas
**Desde GitHub**
1. Entra en [Releases](https://github.com/ccrccne/cozy-gui/releases). Los temas claros están en la versión `v2.2.0` y los oscuros (Cozy GUI Dark) en `dark-v1.1.0`.
2. Abre **Assets** para ver la lista de archivos.
3. Elige el tema que quieras para tu versión de Minecraft. El nombre dice el tema y la versión, por ejemplo `cozy-gui-sky-blue-2.2.0.1.21.1.zip` es Sky Blue para 1.21.1 (termina en `26.3`, `1.21.1` o `1.20.1`).
4. Pulsa el archivo para descargarlo. No lo descomprimas.

**Desde CurseForge** ([Cozy GUI](https://www.curseforge.com/minecraft/texture-packs/cozy-gui) o [Cozy GUI Dark](https://www.curseforge.com/minecraft/texture-packs/cozy-gui-dark))

El botón grande de **Download** / **Install** solo da el archivo más nuevo, que es un solo tema. Para elegir otro:
1. Abre la pestaña **Files** del paquete.
2. En **Game Versions**, elige tu versión de Minecraft.
3. Busca el tema por su nombre, por ejemplo `Cozy GUI 2.2.0 - Sky Blue (1.21.1)`, y pulsa la flecha de descarga.

En la app de CurseForge: abre tu perfil de Minecraft, busca **Cozy GUI**, pulsa el nombre del paquete (no el botón Install), entra en **Files** y elige ahí el tema de tu versión.

### 2. Ponerlos en Minecraft
1. En Minecraft ve a **Opciones → Paquetes de recursos → Abrir carpeta de paquetes** y pon ahí los .zip, sin descomprimir.
2. Vuelve a Minecraft: todos tus temas aparecen a la izquierda.
3. Pulsa la flecha del tema que quieras para pasarlo a la derecha y pulsa **Listo**.

### 3. Cambiar de tema
Devuelve el tema que tienes a la izquierda, pasa otro a la derecha y pulsa **Listo**. Usa un solo tema a la vez; si hay dos a la derecha, manda el que está más arriba.

Funciona en **Minecraft 26.3**, **1.21 / 1.21.1** y **1.20 / 1.20.1** (Java), con Forge, NeoForge, Fabric u OptiFine.

## Cómo se hace
Todo sale de dos scripts de Python (necesitan Pillow y NumPy):
- [`themes.py`](themes.py): las paletas, dibujitos y colecciones de cada tema.
- [`build.py`](build.py): toma las texturas originales del juego y genera un zip por tema y versión. Comprueba que los títulos de los inventarios y el texto de los botones sigan siendo legibles.
- [`preview.py`](preview.py): arma las tarjetas de vista previa.

```bash
python build.py <carpeta con 26.3/assets/..., 1.21.1/assets/... y 1.20.1/assets/...>
```

## Licencia
Los scripts son [MIT](LICENSE). Las texturas son recoloreos de las originales de Minecraft, propiedad de Mojang. No es un producto oficial de Minecraft; no está aprobado ni asociado con Mojang o Microsoft.

Hecho por **ccrccne** · [ccrccne.github.io](https://ccrccne.github.io) · [Ko-fi](https://ko-fi.com/ccrccne)
