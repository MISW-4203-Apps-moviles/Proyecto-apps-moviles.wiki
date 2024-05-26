## Estrategia de perfilamiento

El objetivo del siguiente reporte es anticipar y detectar problemas de desempeño que se puedan presentar en la aplicación Vinilos y que eventualmente puedan desencadenar en GUI lags, errores de tipo ANR, Memory bloats/OOM que a su vez puedan desencadenas igualmente en consumos importante de energía.

Igual que en el sprint anterior, para la realización del siguiente reporte se utilizó la herramienta Profiler de Android para las siguientes métricas:

-CPU
-Memoria
-Threads/Corrutinas y asignación de CPU

### APIs/ Dispositivos utilizados:
- API 32 - Tiramisu - Motorola Droid Maxx
- API 31 - Snow Cone - Samsung Galaxy S7
- API 30 - Red Velvet Cake - Emulador

### Ejecución del Perfilamiento

Las siguientes gráficas muestran los resultados realizados por la herramienta Profiler. En la ejecución del perfilamiento se navegaron todas las pantallas en el siguiente orden:


| Paso | Pantalla | Funcionalidad |
| --- | --- | --- |
| 1 | Selección de tipo de usuario | Se inicia la app, se despliega el layout y se hace click en el botòn "visitante"  |
| 2 | Listado de álbumes | Se hace scroll via swipe gesture, se seleccciona el último álbum |
| 3 | Detalle de álbum | Se presiona el botón coleccionistas en la navegación principal |
| 4 | Listado de coleccionistas | Se presiona el botón Artistas en la navegación principal  |
| 5 | Listado de artistas | Se selecciona el primer artista del listado  |
| 6 | Detalle de artista | Se visualiza el contenido, se presiona el botón regresar dos veces |
| 7 | Selección de tipo de usuario | Se inicia la app, se despliega el layout y se hace click en el botòn "visitante"  |
| 8 | Listado de álbumes | Se hace scroll via swipe gesture, se seleccciona el último álbum |
| 9 | Listado de álbumes | Se hace click en el botón crear álbum y se crea un nuevo álbum |
| 9 | Listado de álbumes | Se hace click en un album y desde este se crea un comentario |


### Resultados

1. Consumo de CPU y memoria
<img width="1697" alt="1" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/548d304a-b986-4511-b1e7-0696bea298ef">



<br><br>
Observaciones:
No hay un consumo significativo de CPU y memoria. Hay que tener en cuenta las optimizaciones que se hicieron en el sprint anterior de acuerdo al primer perfilamiento de la app, y que dichos cambios se replicaron para las mismas funcionalidades del sprint III, por lo que no se esperan mayores inconvenientes.
<br><br>
2. Asignaciones de memoria
<img width="1696" alt="3" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/2662f3e5-bc38-43b0-9c96-eeab3c08f33e">

<img width="1690" alt="4" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/76c31f86-feb5-4f1b-b0d5-b372edf570c3">


<br><br>
3. Consumo de CPU y threads (%)

<img width="1697" alt="5-cpu" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/002fce4c-6ec8-4ed0-9519-58a993b5a6fa">

Observaciones:
De nuevo se observa un consumo adecuado de memoria en la actividad principal (MainActivity).

Conclusiones y bugs reportados:

1. La aplicación no tiene problemas importantes, ya que antes de las pruebas ya se venía haciendo uso de corutinas que permite separar los hilos de ejecución tanto en los viewmodels (viewModelScope.launch) y funciones suspendcomo parte de la libreria Retrofit (i.e suspend fun getAlbums(): List<Album>)


3. En el sprint anterior se implementó a la arquitectura un caché de datos que dio la pauta a nivel de arquitectura para que en el sprint actual las nuevas funcionalidades también se veneficiaran del mismo.

[Ir a la incidencia](https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/issues/110)