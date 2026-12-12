# egida-contenido — Canal de contenido de Égida

Este repositorio alimenta el botón **Buscar actualizaciones** de la app Égida.
La app lee `version.json` de la rama `main` y descarga los paquetes que estén más nuevos.

## Formato de `version.json`
```json
{
  "fecha": "AAAA-MM-DD",
  "nota": "Texto corto que ve el profesor",
  "paquetes": [
    { "id": "men-base", "titulo": "Lineamientos MEN", "version": 2,
      "destino": "contenido",
      "url": "https://raw.githubusercontent.com/dreamhell33/egida-contenido/main/paquetes/men-base.zip" }
  ]
}
```
- **id**: identificador fijo del paquete.
- **version**: súbela cada vez que cambie el contenido; la app solo baja si es mayor a la instalada.
- **destino**: `contenido` (lineamientos/PIAR/base). 
- **url**: debe ser de `raw.githubusercontent.com` o `github.com` (la app rechaza otros dominios).

## Cómo publicar una actualización
1. Sube el `.zip` del paquete a `paquetes/`.
2. Edita `version.json`: sube el número de `version` del paquete.
3. Listo: los profesores lo reciben al pulsar *Buscar actualizaciones*.

Los **módulos de clase** (planeadores por materia/grado) se distribuyen igual, como paquetes aquí
o se comparten como `.zip` para importar desde *Más › Módulos*.
