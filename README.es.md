# R.E.M.

Juego de plataformas 2D hecho con **Godot 4**.

> *How Much Could a "Dream" Affect You?*

## Historia

Edgar is a high school student with an extreme case of laziness. On an ordinary stormy afternoon, his teacher gives the class a free period. Taking advantage of the opportunity, our protagonist falls asleep at his desk. Little did Edgar know that he was about to experience one of the most vivid events of his life.

Survive a fantasy world shaped by your own imagination and memories, where you must find a way to wake up. Dodge enemies and fight your way through the different environments your mind creates... or does it? Discover chests and collect items that will help you uncover the secrets of this world, as fantastical as it is dangerous. Stay sharp, because you wouldn't want to be trapped here forever...

## Cómo se juega

| Acción | Tecla |
|---|---|
| Moverse | Flechas izquierda / derecha |
| Saltar | Flecha arriba, Espacio o Enter |
| Agacharse | Flecha abajo |
| Lanzar el boomerang | `0` |

- Esquiva enemigos y trampas a lo largo de los niveles.
- Abre cofres y recoge objetos que te ayudan a descubrir los secretos de este mundo.
- Llega a la meta de cada nivel para avanzar.
- Al final te espera un jefe final. Con el boomerang puedes golpearlo, pero hace más daño cuando está aturdido.

## Niveles

1. Prólogo
2. Nivel 1: Bosque
3. Nivel 2: Cueva
4. Nivel 3: Nieve
5. Nivel Further: El Más Allá, con el jefe final

## Cómo instalar y ejecutar

### Opción 1: jugar en el navegador

Juega directamente desde la página del juego en itch.io (agrega aquí tu enlace). Haz clic dentro del recuadro para que empiece el audio.

### Opción 2: abrir el proyecto en Godot

1. Descarga e instala **Godot 4.7** desde [godotengine.org](https://godotengine.org/download).
2. Descarga este repositorio (**Code → Download ZIP**) y descomprímelo, o clónalo:
   ```bash
   git clone https://github.com/TU-USUARIO/JUEGO-REM.git
   ```
3. Abre Godot, pulsa **Importar** y selecciona el archivo `project.godot`.
4. Espera a que Godot importe los recursos la primera vez.
5. Pulsa **F5** para ejecutar el juego.

### Exportar a la web

1. En Godot, ve a **Proyecto → Exportar** y elige el preset **Web**.
2. Instala las plantillas de exportación desde **Administrar Plantillas de Exportación** (necesitas la **Compilación Web Monohilo**).
3. Pulsa **Exportar Proyecto** con la ruta `Exports/index.html`.
4. Comprime todos los archivos generados en un `.zip`, con el `index.html` en la raíz.

## Estructura del proyecto

```
Audio/      Música y efectos de sonido
Escenas/    Menú principal, niveles y personajes
Scripts/    Código del juego (GDScript)
Sprites/    Imágenes del jugador, enemigos, fondos, menú y objetos
```

## Tecnología

- Motor: Godot 4.7
- Lenguaje: GDScript
- Renderizador: Compatibilidad (GL Compatibility)

## Créditos

Agrega aquí los nombres del equipo, y los créditos de los recursos de terceros que uses (por ejemplo, los tilesets).
