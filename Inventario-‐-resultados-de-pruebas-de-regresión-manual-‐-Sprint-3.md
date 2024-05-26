## Pruebas manuales de regresión - Sprint 3

Aplicación bajo pruebas (APB) | Vinilos
-- | --
Versión/Hash commit | N/A
Ambiente de pruebas | Todas las pruebas se corren en lo siguientes dispositivos:<br><br> - Motorola Droid Maxx con Android 5 (API 21) Lollipop<br> - Samsung Galaxy S6 Edge con Android 8 (API 26) Oreo <br>- Samsung Galaxy S6 con Android 7 (API 24) Nougat |


### Escenarios de pruebas ejecutados

Id | Fecha | Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | API Dispositivo | Incidencia ID | Resultado | Video
-- |-- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
Q01 | 23/05/24 | @pbohorqueza   |  Funcionalidad para crear un álbum disponible | Funcional | Positivo | Se muestra el botón para creación de álbumes desde el listado de álbumes  |  API 21 , 24,26 | N/A | Exitoso | [Link al video](https://drive.google.com/drive/folders/1Lm3VN-CMXW97QGOVM__8jmN5HVpvxc4T?usp=sharing)
Q02 | 24/05/24 | @nipoanz | Detalle Coleccionista como visitante | Funcional | Positivo | Se muestra la información detallada de un coleccionista | API 21 - 24 - 26 | N/A | Exitoso | [Link-video](https://drive.google.com/drive/folders/1pSqqZQK1_QhGM9xL3pifiwq_1f-pOQ5F?usp=sharing)
Q03 | 24/05/24 | @nipoanz | Detalle Coleccionista como Coleccionista | Funcional | Positivo | Se muestra la información detallada de un coleccionista | API 21 - 24 - 26 | N/A | Exitoso | [Link-video](https://drive.google.com/drive/folders/1pSqqZQK1_QhGM9xL3pifiwq_1f-pOQ5F?usp=sharing)
Q04 | 24/05/24 | @nipoanz | Ver detalle de coleccionista sin conexión a internet | Funcional | Negativo | Se muestra la información detallada de un coleccionista | API 21 - 24 - 26 | N/A | Exitoso | [Link-video](https://drive.google.com/drive/folders/1pSqqZQK1_QhGM9xL3pifiwq_1f-pOQ5F?usp=sharing)
Q05 | 24/05/24 | @nipoanz | Ver detalle de coleccionista con conexión a datos móviles | Funcional | Positivo | Se muestra la información detallada de un coleccionista | API 21 - 24 - 26 | N/A | Exitoso | [Link-video](https://drive.google.com/drive/folders/1pSqqZQK1_QhGM9xL3pifiwq_1f-pOQ5F?usp=sharing)
Q06 | 24/05/24 | @nipoanz | Ver detalle de coleccionista con pantalla horizontal | Funcional | Positivo | Se muestra la información detallada de un coleccionista | API 21 - 24 - 26 | N/A | Exitoso | [Link-video](https://drive.google.com/drive/folders/1pSqqZQK1_QhGM9xL3pifiwq_1f-pOQ5F?usp=sharing)
Q07 | 25/05/24 | @pbohorqueza   |  Funcionalidad para crear un álbum - campos disponibles | Funcional | Positivo | Se muestran los campos para creación de un nuevo álbum: Nombre, URL para cubierta, Fecha de lanzamiento, Género, Sello discográfico, descripción  |  API 21 , 24,26 | N/A | Exitoso | [Link al video](https://drive.google.com/drive/folders/1Lm3VN-CMXW97QGOVM__8jmN5HVpvxc4T?usp=sharing)
Q08 | 25/05/24 | @pbohorqueza   |  Funcionalidad para crear un álbum - guardado exitoso | Funcional | Positivo | Al llenar todos los campos se puede guardar el álbum satisfactoriamente  y se presenta en el listado de álbumes  |  API 21 , 24,26 | N/A | Exitoso | [Link al video](https://drive.google.com/drive/folders/1Lm3VN-CMXW97QGOVM__8jmN5HVpvxc4T?usp=sharing)
Q09 | 25/05/24 | @pbohorqueza   |  Funcionalidad para crear un álbum - campos requeridos | Funcional | Positivo | Al intentar guardar el álbum sin llenar los campos requeridos se muestra un mensaje de error impidiendo guardar el álbum exitosamente  |  API 21 , 24,26 | N/A | Exitoso | [Link al video](https://drive.google.com/drive/folders/1Lm3VN-CMXW97QGOVM__8jmN5HVpvxc4T?usp=sharing)
