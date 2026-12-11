# NULL-NUMBER

Adivina el número secreto del 1 al 100 desde una terminal de texto.

## Cómo jugar

1. Escribe `start` y pulsa Enter.
2. Escribe directamente un número entre `1` y `100` y pulsa Enter.
3. La terminal indicará si el número secreto es mayor o menor.
4. Usa `help` para ver los demás comandos y `records` para consultar tus mejores partidas.

Los récords se guardan en el almacenamiento local del navegador.

## GitHub Pages

El juego es una web estática: no necesita compilación ni dependencias. El workflow de GitHub Actions de `.github/workflows/pages.yml` publica el contenido de la raíz del repositorio.

En GitHub, abre **Settings → Pages** y selecciona **GitHub Actions** como método de publicación. Después de guardar, cada push a `main` desplegará la web automáticamente.
