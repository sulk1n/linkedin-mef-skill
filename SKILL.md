---
name: linkedin-mef
description: Publica reportes diarios de gasto público MEF en LinkedIn. Genera imágenes (nivel_gobierno, top_sectores, inversiones) y las publica con texto automático usando datos de Transparencia Económica MEF.
allowed-tools: Bash
argument-hint: "[--solo-imagen | --solo-descarga | nivel_gobierno | top_sectores | inversiones]"
---

Ejecuta el pipeline de reportes MEF para LinkedIn ubicado en `E:\Proyectos\linkedin\`.

## Argumentos disponibles

| Argumento | Efecto |
|---|---|
| *(sin argumento)* | Descarga datos, genera 3 imágenes y publica en LinkedIn |
| `--solo-imagen` | Solo genera imágenes PNG y PDF, sin publicar |
| `--solo-descarga` | Solo descarga y procesa ETL, sin imagen ni post |
| `nivel_gobierno` | Solo procesa ese reporte |
| `top_sectores` | Solo procesa ese reporte |
| `inversiones` | Solo procesa ese reporte |
| `top_sectores inversiones` | Procesa varios reportes específicos |

## Ejecución

Corre el siguiente comando con los argumentos que el usuario indicó:

```bash
cd "E:/Proyectos/linkedin" && python pipeline_diario.py $ARGUMENTS
```

Muestra al usuario las URLs de los posts publicados y cualquier error relevante del log.
