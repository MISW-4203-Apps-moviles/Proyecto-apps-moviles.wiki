## Pruebas manuales de regresión - Sprint 2

Aplicación bajo pruebas (APB) | Vinilos
-- | --
Versión/Hash commit | N/A
Ambiente de pruebas | Todas las pruebas se corren en lo siguientes dispositivos:<br><br> - Motorola Droid Maxx con Android 5 (API 21) Lollipop<br> - Samsung Galaxy S6 Edge con Android 8 (API 26) Oreo <br>- Samsung Galaxy S6 con Android 7 (API 24) Nougat |


### Escenarios de pruebas ejecutados

ID | Fecha | Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | API Dispositivo | Incidencia ID | Resultado 
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
QA1 |  11/05/24 | @pbohorqueza   |  Navegación al detalle de un álbum  | Funcional | Positivo | Navegación satisfactoria al  detalle de un álbum al hacer click sobre el ítem en el listado de álbumes |  API 21 , 24,26| N/A | Exitoso 
QA2 |  11/05/24 | @pbohorqueza   |  Visualización detalle de un álbum - texto  | Funcional | Positivo | Visualización correcta de los detalles del álbum (título, descripción, nombre del artista, año de lanzamiento)  |  API 21 , 24,26 | N/A | Exitoso 
QA3 |  11/05/24 | @pbohorqueza   |  Visualización detalle de un álbum - imagen  | Funcional | Positivo | Visualización correcta de la portada del álbum en la vista de detalle  |  API 21 , 24,26 | N/A | Bug 
QA4 |  11/05/24 | @pbohorqueza   |  Visualización detalle de un álbum - cambio de orientación | Funcional | Positivo | Visualización correcta de la portada del álbum en la vista de detalle en orientación horizontal  |  API 21 , 24,26 | N/A | Exitoso 
QA5 |  11/05/24 | @pbohorqueza   |  Navegación en página de detalle de un álbum  | Funcional | Positivo | Navegación vertical de la vista de detalle del álbum  |  API 21 , 24,26 | N/A | Exitoso 
QA6 |  11/05/24 | @pbohorqueza   |  Visualización sección de comentarios en el detalle del álbum  | Funcional | Positivo | Visualización del listado de comentarios y botón para agregar comentarios  |  API 21 , 24,26 | N/A | Exitoso 
QA7 |  11/05/24 | @pbohorqueza   |  Persistencia del detalle de álbum sin conexión a internet   | Funcional | Negativo | Al encontrarse en el detalle de un álbum, persiste la información si el dispositivo pierde conexión a internet |  API 21 , 24,26 | N/A | Exitoso | 
QA8 |  11/05/24 | @pbohorqueza   |  Navegación al detalle de álbum sin conexión a internet   | Funcional | Negativo | Navegación al detalle de un álbum cuando no hay conexión a internet - aplicación sigue en funcionamiento |  API 21 , 24,26 | N/A | Exitoso 
QA9 | 11/05/24  | @nipoanz | Listado de álbumes como coleccionista | Funcional | Positivo | Navegación satisfactoria al listado de álbumes como usuario coleccionista | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA10 | 11/05/24  | @nipoanz | Listado de Álbumes como visitante | Funcional | Positivo | Navegación satisfactoria al listado de álbumes como usuario visitante | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA11 | 11/05/24  | @nipoanz | Listado de Álbumes con wifi | Funcional | Positivo | Visualización correcta del listado de álbumes con conexión wifi | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA12 | 11/05/24  | @nipoanz | Listado de Álbumes con datos móviles | Funcional | Positivo  | Visualización correcta del listado de álbumes con datos móviles | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA13 | 11/05/24  | @nipoanz | Listado de Álbumes sin conexión  | Funcional | Negativo | Visualización incorrecta del listado de álbumes cuando no hay conexión wifi | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA14 | 11/05/24  | @nipoanz | Listado de Álbumes con pantalla en horizontal | Funcional | Positivo | Visualización correcta del listado de los álbumes cuando el teléfono está en posición horizontal | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA15 | 11/05/24  | @oa.garcia2| Listado de Coleccionistas| Funcional | Positivo | Visualización correcta del listado de coleccionistas | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA16 | 11/05/24  | @oa.garcia2| Listado de Coleccionistas pantalla horizontal| Funcional | Positivo | Visualización correcta del listado de coleccionistas en posición horizontal | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA17 | 11/05/24  | @oa.garcia2| Listado de Artistas | Funcional | Positivo | Visualización correcta del listado de artistas | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA18 | 12/05/24  | @oa.garcia2| Detalle de Artista | Funcional | Positivo | Visualización correcta del detalle de un artista | API 21 - API 24 - API 25 | N/A |  Exitoso 
QA19 | 12/05/24  | @oa.garcia2| Detalle de artista - navegación a álbum | Funcional | Positivo | Navegación a un  álbum desde el listado de un artista | API 21 - API 24 - API 25 | N/A |  Exitoso 

