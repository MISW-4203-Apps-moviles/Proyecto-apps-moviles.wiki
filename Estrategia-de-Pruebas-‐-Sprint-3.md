## Estrategia de Pruebas - Versión 3

**Notas de esta versión**
- Se agrega estrategía de pruebas de accesibilidad
- Se agrega estrategia de pruebas de pruebas de reconocimiento (aleatorias y de exploración sistemática)


### 1. Aplicación bajo pruebas

**1.1.** **Nombre Aplicación:** Vinilos

**1.2.** **Versión:** 3.0

**1.3.** **Descripción:** Vinilos es una aplicación móvil Android que permite visualizar y gestionar contenido asociado a coleccionistas de música.

**1.4.** **Funcionalidades Core**:

- Listado y detalle de álbumes (todos los usuarios)
- Creación de nuevo álbum (usuario coleccionista)
- Comentar un álbum (usuario coleccionista)
- Listado y detalle de artistas (todos los usuarios)
- Listado y detalle de coleccionistas (todos los usuarios)

***

### 2. Contexto de la estrategia de pruebas

**2.1.** **Objetivos**

- Diseñar pruebas manuales a través de la documentación de funcionalidades y escenarios que faciliten las pruebas de regresión de los flujos asociados a las funcionalidades core definidas en el punto 1.4.

- Conducir pruebas automatizadas de análisis de código estático mediante **Sonar Cloud**, e integrar está herramienta al proceso de integración contínua.

- Conducir análisis de desempeño mediante el perfilamiento de la aplicación mediante la herramienta **Profile** de Android Studio

- Conducir pruebas automatizadas E2E para detectar y corregir defectos que puedan afectar la experiencia del usuario en las funcionalidades core definidas anteriormente (1.4), y sus respectivos flujos. Estas pruebas también permitirán garantizar que todas las partes del sistema asociadas a las funcionalidades core funcionen de manera integrada.  

- Implementar generación de datos aleatorios y así validar escenarios con datos inesperados o no predecibles, e igualmente integrando estas técnicas con herramientas de automatización que agilicen estos procesos.

- Correr pruebas de accesibilidad que permitan tener un producto que sea usable por diferentes usuarios con discapacidades (**Accessibility Scanner**), y así mismo mejorar las mejores prácticas igualmente asociadas a accessibilidad en Jetpack Compose.

- Correr pruebas de pruebas de reconocimiento (aleatorias y de exploración sistemática), con las herramientas Monkey y Firebase

**2.2. Duración de la iteración de pruebas**

**Sprint 1**

Documentación de escenarios para pruebas de regresión manual e Implementación y ejecución de pruebas automatizadas E2E

Duración: 2 semanas

Objetivos:

- Documentar los escenarios de pruebas de regresión de la aplicación a usarse durante los diferentes sprints, realizar estas pruebas sobre las funcionalidades y escenarios asociados a la entrega de este sprint, y documentar los hallazgos.
- Configuración, implementación y ejecución de frameworks de pruebas end-to-end (E2E) utilizando Jetpack Compose Testing APIs (ComposeTestRule) y JUnit para validar la funcionalidad de la aplicación en los escenarios asociados a las funcionalidades de las historias asociadas al entregable del sprint

**Sprint 2**


Pruebas de regresión manual, ejecución de pruebas automatizadas E2E, y configuración e implementación de pruebas de código estático en el pipeline de CICD a través del API de **Sonar Cloud**, análisis de desempeño de la aplicación mediante la herramienta Profiler de Android Studio.

Duración: 2 semanas

Objetivos:

- Configuración de Sonar Cloud y generación de pruebas automatizadas de análisis de código estático. De igual manera se implementará Sonar Cloud en github de acuerdo al proceso Gitflow, lo que permitirá detectar errores (vulnerabilidades, coding smells, prácticas de código) una vez se crean los Pull requests hacia la rama Develop.
- Generación de pruebas de perfilamiento de la aplicación para detectar problemas de rendimiento a nivel de CPU y Memoria (asignación en hilos y componentes).
- Realizar pruebas de regresión manual sobre las funcionalidades y escenarios asociados a la entrega de los sprint 1 y 2.
- Implementación y ejecución del framework de pruebas end-to-end (E2E) utilizando Jetpack Compose Testing APIs y JUnit para validar la funcionalidad de la aplicación en los escenarios asociados a las funcionalidades de las historias asociadas al entregable del sprint 2


**Sprint 3**

Pruebas de regresión manual, ejecución de pruebas automatizadas E2E, y pruebas E2E incluyendo estrategias de Datos Aleatorios con kotlin-faker, pruebas de accesibilidad, y pruebas de reconocimiento.

Duración: 2 semanas

Objetivos:

- Realizar pruebas de regresión manual sobre las funcionalidades y escenarios asociados a la entrega de los sprint 1, 2 y 3.
- Ejecución del framework de pruebas end-to-end (E2E) para validar la funcionalidad de la aplicación en los escenarios asociados a las funcionalidades de las historias asociadas al entregable del sprint 3
- Ejecutar pruebas utilizando datos aleatorios con kotlin-faker para evaluar el comportamiento y la estabilidad de la aplicación frente a los escenarios de entrada de datos asociados a las historias del sprint.
- Generación de pruebas automatizadas de análisis de código estático con Sonar Cloud
- Generación de pruebas de perfilamiento de la aplicación para detectar problemas de rendimiento a nivel de CPU y Memoria (asignación en hilos y componentes).
- Correr pruebas de **accesibilidad** con la herramienta Accesibility Scanner y de igual manera revisar e implementar las mejores prácticas recomendadas para Jetpack Compose como el uso de atributos contentDescription y agregarlos al archivo strings.xml para su reuso.
- Correr pruebas de reconocimiento (aleatorias y de exploración sistemática), con las herramientas Monkey y Firebase

***

### 3. Presupuesto de pruebas

**3.1.** **Recursos Humanos**  

**Perfil 1: Ingeniero de Automatización Senior**

**Nombre**: Andrés García

**Experiencia:** 7 años en automatización de pruebas de software.

**Habilidades Técnicas**

- Especializado en pruebas automatizadas usando herramientas como Appium, Selenium WebDriver y JUnit.
- Amplios conocimientos en lenguajes de programación como Node, Python y Kotlin.
- Experiencia en diseño y desarrollo de frameworks de automatización robustos.
- Competente en el uso de sistemas de control de versiones como Git y SVN.

**Experiencia Laboral**

- Desarrolló suites de pruebas automatizadas para aplicaciones móviles y web.
- Lideró la implementación de estrategias de automatización que mejoran la eficiencia del proceso de pruebas.
- Trabajó en entornos ágiles, colaborando con equipos multifuncionales para garantizar la calidad del software.

**Perfil 2: Ingeniero de Automatización Senior**

**Nombre:** Felipe Valencia

**Experiencia:** 6 años en pruebas automatizadas y desarrollo de frameworks.

**Habilidades Técnicas:**

- Especializada en pruebas automatizadas con herramientas como Kraken, Espreso y Robot Framework.
- Conocimientos avanzados en lenguajes de programación como JavaScript, Python y C#.
- Experiencia en diseño y mejora de frameworks de automatización º personalizados.
- Habilidad en el uso de sistemas de control de versiones como Git y Mercurial.

**Experiencia Laboral**

- Diseñó y mantuvo suites de pruebas automatizadas para aplicaciones de gran escala.
- Implementó soluciones de automatización que redujeron el tiempo de prueba y aumentaron la calidad del software.
- Colaboró activamente en equipos ágiles, facilitando la integración de pruebas automatizadas en ciclos de desarrollo.

**Perfil 3: Ingeniera de automatización Senior**

**Nombre:** Paula Bohorquez

**Experiencia**: 5 años en pruebas de software, especializada en automatización.

**Habilidades Técnicas:**

- Amplia experiencia en pruebas automatizadas utilizando herramientas como Cypress, Selenium y Puppeteer,Kraken,Cucumber
- Conocimientos avanzados en lenguajes de programación como JavaScript, Python y/o Java.
- Experiencia en diseño, desarrollo e implementación de frameworks de automatización.
- Capacidad para trabajar con sistemas de control de versiones (Git, SVN, etc.).  

**Experiencia Laboral:**

- Diseñó y desarrolló suites de pruebas automatizadas para aplicaciones web complejas.
- Implementó estrategias de automatización que aumentaron la eficiencia en la detección de defectos.
- Trabajó en equipos ágiles, colaborando estrechamente con desarrolladores y analistas de pruebas.

**Perfil 4: Ingeniero de Automatización Senior**

**Nombre:** Nicolas Potier

Experiencia: 7 años en ingeniería de software y pruebas.  

**Habilidades Técnicas:**

- Amplia experiencia en pruebas de integración y de extremo a extremo (E2E).
- Conocimientos profundos en herramientas de automatización como Selenium, WebDriver, Cucumber,Gherkin
- Competencia en desarrollo y ejecución de pruebas en diferentes tipos de aplicaciones (web, móvil, API).
- Conocimientos sólidos en metodologías ágiles y herramientas de gestión de pruebas (Jira, TestRail, etc.).

**Experiencia Laboral:**

- Lideró equipos de automatización para proyectos complejos, implementando estrategias de pruebas efectivas.
- Desarrolló y mantuvo frameworks de pruebas robustas para aplicaciones web y móviles.
- Experiencia en la implementación de pruebas continuas (CI/CD) para mejorar la calidad del software.

**3.2.** **Recursos Computacionales**

**Computadores Personales:**

- 3 Computadores para pruebas Apple Mac OS Ventura 13.6.1 Procesador M1 Max 32GM RAM 1TB de capacidad
- 1 Computador para pruebas PC, Windows 11 32GB RAM 1TB de capacidad, Intel de 9 núcleos  

**Dispositivos Móviles:**

- Motorola Droid Maxx con Android 5 (API 21) Lollipop
- Samsung Galaxy S6 Edge con Android 8 (API 26) Oreo
- Samsung Galaxy S6 con Android 7 (API 24) Nougat  

**Restricciones y Consideraciones:**

- **Recursos de Dispositivos**: No contamos con una amplia gama de dispositivos Android aunque tenemos versiones que cumplen con el requisito mínimo. Aunque no ideal, para versiones más recientes nos apoyaremos en los emuladores de Android Studio.
- **Conectividad de Red:** Los dispositivos deben tener acceso a la red con diferentes condiciones de velocidad para simular pruebas distribuidas y evaluar el rendimiento en entornos de red realistas.

**3.3.** **Recursos Económicos para la contratación de servicios/personal:**

**Costos de Recursos Humanos:**

- Cuatro Ingenieros Senior: 64 horas/persona
- Costo por ingeniero Senior: COP $21,978 / hora  
    fuente: <https://co.talent.com/salary?job=ingeniero+de+automatizaci%C3%B3n+senior>  

- Costo total para los cuatro ingenieros: COP $21,978 x 64 horas x 4 personas = COP $5,626,368

**Otros Gastos Relacionados con Pruebas:**

Adquisición de un dispositivo Android adicional de pruebas por renting:  
COP $40,000/Mes

**Presupuesto Total:**

Presupuesto total = Costo de Recursos Humanos + Otros Gastos  
<br/>Total:

- COP $5,626,368 - recursos humanos
- COP $80,000
- Total: COP $5.706.368

***

### 4. TNT (Técnicas, Niveles y Tipos) de pruebas:

| **Objetivo** | **Nivel** | **Tipo** | **Técnica** |
| --- | --- | --- | --- |
| Conducir pruebas automatizadas de análisis de código estático mediante **Sonar Cloud**, e integrar está herramienta al proceso de integración contínua. | Sistema | No funcionales, Caja blanca, Mixta | APIs de automatización |
| Conducir análisis de desempeño mediante el perfilamiento de la aplicación mediante la herramienta **Profile** de Android Studio. | Sistema | No funcionales, Caja blanca, Mixta | APIs de automatización |
| Diseñar y realizar pruebas manuales a través de una documentación de funcionalidades y escenarios que faciliten las pruebas de regresión de los flujos asociados a las funcionalidades core definidas en el punto 1.4. | Sistema | Funcionales, Caja negra, Mixta | Pruebas de regresión manual |
| Conducir pruebas automatizadas E2E para detectar y corregir defectos que puedan afectar la experiencia del usuario en las funcionalidades core definidas anteriormente (1.4), y sus respectivos flujos. Estas pruebas también permitirán garantizar que todas las partes del sistema asociadas a las funcionalidades core funcionen de manera integrada. | Sistema | Funcionales, Caja negra, mixta | APIs de automatización |
| Implementar generación de datos aleatorios con faker-kotlin y así validar escenarios con datos inesperados o no predecibles y situaciones de límite | Sistema | Funcionales, Caja negra, Mixta | APIs de automatización |
| Correr pruebas de accesibilidad con Accesibility Scanner que permitan tener un producto que sea usable por diferentes usuarios con discapacidades | Sistema | No Funcionales, Caja negra, Mixta | APIs de automatización |
| Revisión de código para asegurar las las prácticas de accesibilidad estén implementadas en Jetpack Compose | Sistema | No Funcionales, Caja blanca, Mixta | Análisis de código estático de forma manual |
| Correr pruebas de reconocimiento (aleatorias y de exploración sistemática) | Sistema | Funcionales, Caja blanca, Mixta | APIs de automatización |

***


### 5. Distribución de Esfuerzo

A continuación se lista la distribución de esfuerzo a lo largo de las ocho semanas para la implementación de los objetivos mencionados anteriormente. El enfoque de esta estrategia como se ha mostrado anteriormente es la realización de pruebas automatizadas, mayoritariamente end to end y de sistema.

**Sprint 1: Implementación y ejecución de pruebas automatizadas E2E, y pruebas de regresión manual**

**Duración 2 semanas**

Ingenieros Senior (3 y 4): Se enfocarán en la configuración y ejecución de las pruebas E2E asociadas a componentes y escenarios del sprint, pruebas de regresión manual y la documentación de las incidencias encontradas.  
<br/>Ingenieros Senior (1 y 2): Se enfocarán en la documentación de los escenarios de prueba.

**Sprint 2: Pruebas E2E, pruebas de regresión manual, configuración y ejecución de pruebas de código estático con Sonar Cloud, Análisis de desempeño mediante el perfilamiento de la aplicación mediante la herramienta **Profile** de Android Studio**

**Duración 2 semanas**

Ingenieros Senior (1 y 2): Se enfocarán en la ejecución de las pruebas E2E asociadas a componentes y escenarios del sprint, pruebas de regresión manual y la documentación de las incidencias encontradas.

Ingenieros Senior (2 y 4): Implementación y configuración de Sonar Cloud y ejecución de Perfilamiento de la aplicación para pruebas de rendimiento anivel de CPU y Memoria.

**Sprint 3: Pruebas E2E incluyendo estrategias de Datos Aleatorios con kotlin-faker, pruebas de regresión manual, pruebas de accesibilidad, pruebas de performance **

Ingenieros Senior (1 y 2): Se enfocarán en la ejecución de las pruebas E2E asociadas a componentes y escenarios del sprint, pruebas de regresión manual, y la documentación de las incidencias encontradas.

Ingenieros Senior (2 y 4): Perfilamiento de la aplicación para pruebas de rendimiento a nivel de CPU y Memoria, ejecución de pruebas de accesibilidad, y pruebas de reconocimiento.