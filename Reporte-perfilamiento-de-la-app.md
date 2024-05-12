## Estrategia de perfilamiento

El objetivo del siguiente reporte es anticipar y detectar problemas de desempeño que se puedan presentar en la aplicación Vinilos y que eventualmente puedan desencadenar en GUI lags, errores de tipo ANR, Memory bloats/OOM que a su vez puedan desencadenas igualmente en consumos importante de energía.

Para la realización del siguiente reporte se utilizó la herramienta Profiler de Android para las siguientes métricas:

-CPU
-Memoria
-Threads/Corrutinas y asignación de CPU

### APIs/ Dispositivos utilizados:
API 32 - Tiramisu - Motorola Droid Maxx
API 31 - Snow Cone - Samsung Galaxy S7

### Ejecución del Perfilamiento

Las siguientes gráficas muestran los resultados realizados por la herramienta Profiler. En la ejecución del perfilamiento se navegaron todas las pantallas en el siguiente orden:


| Pantalla | Funcionalidad |
| --- | --- |
| Selección de tipo de usuario | Se inicia la app, se despliega el layout y se hace click en el botòn "visitante"  |
| Listado de álbumes | Se hace scroll via swipe gesture, se seleccciona el último álbum |
| Detalle de álbum | Se presiona el botón coleccionistas en la navegación principal |
| Listado de coleccionistas | Se presiona el botón Artistas en la navegación principal  |
| Listado de artistas | Se selecciona el primer artista del listado  |
| Detalle de artista | Se visualiza el contenido, se presiona el botón regresar dos veces |
| Selección de tipo de usuario | Se inicia la app, se despliega el layout y se hace click en el botòn "visitante"  |
| Listado de álbumes | Se hace scroll via swipe gesture, se seleccciona el último álbum |
