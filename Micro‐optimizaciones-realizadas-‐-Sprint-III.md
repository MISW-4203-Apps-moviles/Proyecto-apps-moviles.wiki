Respecto a las micro-optimizaciones realizadas, y de acuerdo al documento de estratega de pruebas para el sprint 3, se utilizaron dos herramientas para el análisis del código estático y de acuerdo a los resultados, se realizaron las micro optimizaciones pertinentes.

Por un lado, para esta iteración se volvió a ejecutar **Sonar Cloud** para el análisis del código incluyendo errores y prioridades de acuerdo a estas categorías:
Seguridad/vulnerabilidades, fiabilidad, y mantenibilidad.

Se detectan errores dentro de la categoría de mantenibilidad, asociado sobretodo a imports de librerias no usadas en el código lo que puede degradar el performance, funciones con mas parámetros de los permitidos, y code smells asociados a strings quemados, y código comentareado:

<img width="1411" alt="Screenshot 2024-05-26 at 12 00 41 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/b6ebc27a-9694-4bc8-a3a0-a97def90dcd6">

<img width="964" alt="Screenshot 2024-05-26 at 12 01 36 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/5bad6ce4-d124-439c-b1c1-b2b7317b90e1">

<img width="956" alt="Screenshot 2024-05-26 at 12 02 40 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/b1ca749c-d44c-4219-9344-c3461264c26e">


De acuerdo a esto, se priorizan y asignan las micro-optimizaciones y se crean PRs para realizar estas tareas:
- https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/pull/129



<img width="916" alt="Screenshot 2024-05-26 at 12 21 43 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/dd3a6e8b-786d-4166-b020-fa9bc8de13f8">





