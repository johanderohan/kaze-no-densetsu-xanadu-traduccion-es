# Kaze no Densetsu Xanadu — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/pc-engine-cd/kaze-no-densetsu-xanadu)**.

**[Descargar el parche v1.1](https://github.com/johanderohan/kaze-no-densetsu-xanadu-traduccion-es/releases/tag/v1.1)** · PC Engine Super CD-ROM² · En revisión

Traducción del japonés al castellano de España de *Kaze no Densetsu Xanadu* (*The Legend of Xanadu*), el juego de acción y rol de Nihon Falcom de 1994.

**Para empezar por el principio, elige Prólogo** y selecciona una ranura de memoria. Nueva partida comienza en el muelle de Ictia.

## Qué incluye

- Diálogos de la aventura, conversaciones opcionales, pistas, tiendas, inventario, equipo y objetos de los capítulos.
- Menús de inicio, guardado, aventura y acción, carteles del modo prémium y créditos.
- 699 subtítulos en castellano con las voces japonesas intactas.
- Fuente latina con tildes, diéresis, eñes y signos de apertura. Los nombres se distinguen del diálogo por el color.

## Cómo instalarlo

Si vienes de la v1.0, vuelve a aplicar el parche al IMG japonés original.

Necesitas tu propia copia japonesa de la primera entrega. La descarga contiene solo el parche.

1. Comprueba el tamaño y el MD5 del **IMG completo**. Es el volcado trurip de 17 pistas en una sola imagen. Las pistas 2 y 17 son de datos. Una ISO, un CHD o varios archivos BIN separados no sirven como entrada.
2. Conserva el original y duplica la carpeta del juego. En Delta Patcher selecciona el IMG de la copia y el archivo `Kaze-no-Densetsu-Xanadu-ES-v1.1.xdelta`. También puedes aplicar el parche con xdelta3.
3. En la copia, el IMG traducido debe tener el nombre indicado en la línea `FILE` del CUE. Si usas la orden de abajo, sustituye los nombres de ejemplo por tus rutas, dejando el original y el resultado en carpetas distintas.
4. Comprueba el MD5 del resultado. Abre el **CUE de la copia** con un emulador compatible con Super CD-ROM² y System Card 3.00. Empieza sin cargar estados de emulador de otra versión.

```sh
xdelta3 -d -s "original/Juego.img" "Kaze-no-Densetsu-Xanadu-ES-v1.1.xdelta" "castellano/Juego.img"
```

| Archivo | Bytes | MD5 |
|---|---:|---|
| IMG japonés | 628.753.104 | `534e8dbc7d2be8583a9f060b0cfb060f` |
| IMG en castellano | 628.753.104 | `735805b4852604fcf988516a26f86e37` |

| Archivo | SHA-256 |
|---|---|
| IMG japonés | `62768dc008663019fbc28174ab377082ba116febefaaf4a0d4c4b753ff0a8c3f` |
| IMG en castellano | `b7aee64bc33e67afb613bb866135a35976026acb747e5c8e84e2b51c1ad23ef4` |
| Parche | `d26a2d5e3fe2adc8cad874c70e265238a30c68a0ed8467e6eb1456b48848279a` |

## Comprobaciones y límites

Se ha probado con Beetle PCE Fast v1.31.0.0 en Linux y System Card 3.00 japonesa. Desde una partida nueva se han recorrido el muelle, la iglesia, la tienda y el combate con limos. Se han comprobado la compra de una daga, la recogida de gemas y el guardado con carga tras reiniciar.

Se han revisado 4.486 destinos y 9.460 referencias de texto en los módulos de aventura. Las pruebas de subtítulos comparan la imagen del emulador con los caracteres previstos. Parte de las comprobaciones de escenas, combates finales, inventario y modo prémium usa accesos dirigidos. El parche se ha reaplicado sobre una copia limpia y el resultado coincide byte a byte.

**Quedan pendientes** una partida completa, las pruebas en consola física y la revisión humana independiente. La traducción, la transcripción del audio y la revisión se han realizado con ayuda de IA. Puede haber errores de interpretación, sobre todo con varias voces o música de fondo. La burla de la emboscada se ha reconstruido por contexto debido al ruido de la batalla. En un cambio de plano durante el encuentro con Crene, una frase aparece unos 0,37 segundos tarde.

Se conservan los logotipos y las grafías originales del reparto, que en algunos casos difieren de la adaptación castellana. GEM abrevia gemas en los precios.

Si encuentras un fallo, abre una incidencia indicando el capítulo, el lugar, el emulador y los pasos para reproducirlo. Una captura ayuda. No adjuntes el juego ni la BIOS.

## Historial

### v1.1 · 17 de diciembre de 2026

- Seis subtítulos nuevos recuperan diálogos del prólogo y del final, incluida la indicación de ir a la capital.
- Se corrige la orden de atacar por ambos flancos durante la emboscada de Macria.
- Se ajusta la sincronización del diálogo de Ánemos y Zid y el aviso de llegada del barco.

### v1.0 · 17 de diciembre de 2026

Primera versión pública del parche con el guion, la interfaz y los subtítulos en castellano.

## Créditos y aviso

Traducción y adaptación técnica de johanderohan. Se emplean glifos de la fuente de terminal X11 6×12 de dominio público y un rótulo compuesto con Liberation Serif. Las pruebas se realizaron con Beetle PCE Fast y el parche se generó con xdelta3.

Proyecto no oficial y sin afiliación con Nihon Falcom ni NEC. El juego, sus marcas y sus materiales pertenecen a sus respectivos titulares. No se distribuyen la imagen del disco, la música ni el software de sistema.
