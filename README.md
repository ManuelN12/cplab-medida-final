# Estación CP-Lab · Medida, entrega final (TIA Portal)

Entrega final de la **estación de Medida** de la CP-Lab de Festo en la máquina real (ET 200SP, TIA Portal V20, SCL). Parte de un proyecto de grupo: cada estación de la línea es de un alumno y todas comparten el tag RFID del palet.

Partes anteriores:

1. [Estación manual con RFID](https://github.com/ManuelN12/cplab-estacion-manual) (simulación, CIROS)
2. [Estación de Medida](https://github.com/ManuelN12/cplab-estacion-medida) (simulación, CIROS)
3. [Estación de Medida en la máquina real](https://github.com/ManuelN12/cplab-medida-real)
4. **Entrega final** (este repositorio)

## Qué añade esta entrega

| Mejora | Estado |
| --- | --- |
| Tag RFID con el reparto acordado por el grupo: ventana de 28 bytes desde la dirección 2 (`UDT_TagMedida`) | En curso |
| Tolerancia leída del tag (RangoMin / RangoMax que escribe Front Cover) | Pendiente |
| Sin tapa no se deja pasar el palet | Pendiente |
| Estado y código de error de la pieza en el bloque Genérico | Pendiente |
| HMI en el Comfort Panel de la estación | Pendiente |
| Encoder | Pendiente |

## Contenido

```
cplab-medida-final/
├── README.md
├── tia/    proyecto de TIA Portal V20
├── src/    código de los bloques en texto
└── docs/   documentación
```
