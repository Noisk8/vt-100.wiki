Welcome to the vt-100 wiki!


Los terminales ANSI-ready deberían funcionar bien, aunque lo ideal es un Terminal VT100 de Digital Equipment Corporation conectado a 9600 baudios. Muchas de estas animaciones pasarán volando a velocidades modernas, cuando fueron concebidas para moverse mucho más despacio. 

Los archivos en sí son simplemente texto con instrucciones de movimiento del cursor, borrando y eliminando los caracteres necesarios para aparecer animados. Suelen representar un largo proceso artesanal realizado por una sola persona para contar una historia. Algunos de estos archivos pueden datar de los años 60 y 70.

## Análisis Técnico: Animaciones en Terminal con Archivos VT y el Comando PV

## 1. Introducción al Sistema VT-100

Los archivos `.vt` son secuencias de comandos diseñadas para terminales compatibles con VT-100, un estándar histórico de terminal que estableció muchas de las secuencias de escape ANSI que seguimos usando hoy.

## 2. El Comando `pv` (Pipe Viewer)

`pv` es una herramienta de monitoreo que controla el flujo de datos a través de una tubería (pipe) en sistemas Unix/Linux.

### Parámetros clave en los scripts VT-100:
```bash
pv beer.vt -q -L 300
```

- `-q`: Modo silencioso (quiet), suprime la barra de progreso
- `-L 300`: Limita la tasa de transferencia a 300 bytes por segundo

## 3. Estructura de los Archivos VT

Los archivos `.vt` contienen:
- **Secuencias de escape ANSI**: Comandos especiales que comienzan con el carácter de escape (`\033` o representado como `[`)
- **Caracteres ASCII**: Para dibujar elementos visuales en la pantalla
- **Secuencias de control**: Para manipular la presentación visual

### Secuencias de escape principales:
| Secuencia | Función |
|-----------|---------|
| `[?25l`   | Oculta el cursor |
| `[2J`     | Limpia toda la pantalla |
| `[r;cH`   | Posiciona el cursor en fila `r`, columna `c` |
| `[1;24r`  | Define región de desplazamiento |

## 4. Proceso Técnico de Animación

### Flujo de datos:
1. **Lectura secuencial**: El archivo `.vt` se lee byte por byte
2. **Control de velocidad**: `pv` limita el flujo a 300 bytes/segundo
3. **Interpretación**: La terminal procesa las secuencias de escape
4. **Ejecución**: Se realizan las operaciones de posicionamiento, dibujo y borrado
5. **Visualización**: El resultado es una animación ASCII fluida

### Mecanismo de animación:
```
Archivo .vt → pv (-L 300) → Terminal → Interpretación de secuencias → Animación visual
```

## 5. Creación de la Ilusión de Movimiento

La animación se logra mediante:

- **Posicionamiento preciso**: Uso de `[r;cH` para colocar caracteres en coordenadas específicas
- **Temporización controlada**: `pv -L 300` crea un ritmo constante entre "fotogramas"
- **Actualización selectiva**: Redibujado de solo las partes que cambian entre fotogramas
- **Limpieza estratégica**: Uso de `[2J` o redibujado con espacios para borrar elementos anteriores

## 6. Ejemplo Técnico del Archivo bambi.vt

```
[?25l                 # Oculta el cursor
[1;24r                # Define región de desplazamiento
[2J                   # Limpia la pantalla
[10;1H The Adventures of BAMBI   # Posiciona y dibuja texto
[15;1H Number One : BAMBI versus GODZILLA   # Siguiente línea de texto
[16;1H                # Posicionamiento para animación
...                   # Múltiples comandos de posicionamiento y dibujo
```

## 7. Ejecución en Bucle con loop.sh

El script `loop.sh` ejecuta este proceso indefinidamente:

```bash
for (( ; ; ))
do
  pv beer.vt -q -L 300
  # O alternativamente desde la web:
  curl -s "http://artscene.textfiles.com/vt100/beer.vt" | pv -q -L 300
done
```

Este bucle infinito permite que la animación se repita continuamente hasta que el usuario la interrumpa con Ctrl+C.

## 8. Conclusión

La combinación de secuencias de escape VT-100 y el control de flujo proporcionado por `pv` crea un sistema de animación simple pero efectivo, aprovechando tecnologías de terminal que han existido desde la década de 1970 para crear experiencias visuales dinámicas en un entorno de texto puro.
