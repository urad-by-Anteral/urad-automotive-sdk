# uRAD Automotive SDK

**SDK oficial del radar Automotive de [uRAD](https://urad.es) (Anteral)** —
placa de evaluación mmWave de 77 GHz basada en el **AWR1843AoP** de Texas
Instruments (antena en el encapsulado).

*Read this in [English](README.md).*

## Estructura del repositorio

| Directorio | Contenido |
|---|---|
| [`docs/`](docs) | Manual de usuario y guía del adaptador para Raspberry Pi (EN/ES) |
| [`mechanical/`](mechanical) | Modelo 3D de la placa (STEP); la lente de PLA para level sensing está en [`applications/level_sensing/lens/`](applications/level_sensing/lens) |
| [`firmware/`](firmware) | Guía de flasheo; los binarios están en [Releases](../../releases) |
| [`applications/`](applications) | Aplicaciones del producto (level sensing, short range radar, automated parking) |

## Inicio rápido (demo out-of-box)

1. Flashea el firmware out-of-box (`out_of_box_1843_aop.bin`, en
   [Releases](../../releases)) — véase [`firmware/README.md`](firmware/README.md).
2. Instala el SDK Python [urad-mmwave](https://github.com/urad-by-Anteral/urad-mmwave-core):

   ```bash
   pip install git+https://github.com/urad-by-Anteral/urad-mmwave-core.git
   ```

3. Ejecuta la demo con el perfil de este producto (identifica antes tus
   puertos COM):

   ```bash
   urad-mmwave --config profiles/automotive/config_radar.json --data-port COM7 --control-port COM8
   ```

   Añade `--gui` para el visor de nube de puntos en tiempo real. La
   referencia completa de configuración está en el README de
   [urad-mmwave-core](https://github.com/urad-by-Anteral/urad-mmwave-core).

## Aplicaciones

### Level Sensing de alta precisión

Medida de distancia con precisión milimétrica (12–150 m) con firmware
dedicado. El cliente Python forma parte del SDK común:

```bash
urad-level-sensing --model AWR --control-port COM8 --data-port COM7 --max-distance 12
```

Las implementaciones de referencia en C++ y Arduino, junto con el informe de
rendimiento, están en
[`applications/level_sensing/`](applications/level_sensing). Una
lente de PLA imprimible en 3D (versión abierta y cerrada) reduce el campo
de visión a unos 10° × 10°: véase [`applications/level_sensing/lens/`](applications/level_sensing/lens)
(documentación en inglés).

### Short Range Radar

Detección de objetos por zonas: la nube de puntos se acumula en una
rejilla de anillos de 1 m por sectores de 30° y una zona da la alarma tras
varias detecciones consecutivas. Funciona sobre el firmware out-of-box,
con el cliente `urad-short-range-radar` de urad-mmwave (vista en tiempo
real con `--gui` y reproducción de grabaciones con `--replay`):

```bash
urad-short-range-radar --config applications/short_range_radar/config_radar.json --gui
```

Véase [`applications/short_range_radar/`](applications/short_range_radar).


### Automated Parking

El laboratorio Automated Parking de TI: un solo radar cubre una zona 2D de
largo alcance (hasta 50 m) y otra 3D de corto alcance (hasta 10 m, con la
altura de cada punto) mediante dos subtramas. Graba `xwr18xx_mmw_aop_demo.bin` desde las
Releases y ejecuta el cliente `urad-parking` de urad-mmwave:

```bash
urad-parking --config applications/automated_parking/config_radar.json --gui
```

Véase [`applications/automated_parking/`](applications/automated_parking).

## Recursos de Texas Instruments

La documentación de TI que antes acompañaba a este SDK está disponible en TI:
la guía del [mmWave SDK](https://www.ti.com/tool/MMWAVE-SDK) (incluido el
formato de datos UART de la demo out-of-box) y el
[TI Resource Explorer](https://dev.ti.com).

## Licencia

El código y la documentación de Anteral se publican bajo licencia
[MIT](LICENSE). El firmware y la documentación de Texas Instruments siguen
sujetos a sus respectivas licencias de TI.
