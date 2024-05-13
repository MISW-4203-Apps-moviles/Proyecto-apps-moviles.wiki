Respecto a las micro-optimizaciones realizadas, y de acuerdo al documento de estratega de pruebas para el sprint 2, se utilizaron dos herramientas para el análisis del código estático y de acuerdo a los resultados, se realizaron las micro optimizaciones pertinentes.

Por un lado, se implementó **Sonar Cloud** y se configuró en el proceso de GitFlow del proyecto, lo que quiere decir que una vez se crea un Pull Request, Sonar Cloud hace un análisis del código e incluye errores y prioridades de acuerdo a diferentes categorías:
Seguridad/vulnerabilidades, fiabilidad, y mantenibilidad.

Una vez se configura la herramienta y se hace un primer scan, solo se detectan errores dentro de la categoría de mantenibilidad, asociado sobretodo a imports de librerias no usadas en el código lo que puede degradar el performance, variables no fuertemente tipadas, código redundante y algunos code smells:

<img width="1687" alt="Screenshot 2024-05-12 at 12 50 51 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/31166a82-145e-4ad6-b47e-aa49d424ecee">

De acuerdo a esto, se priorizan y asignan las micro-optimizaciones y se crean PRs para realizar estas tareas:
- https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/pull/104
- https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/pull/111
<br>
<br>
Y de igual manera el mismo PR nos permite visualizar en el pipeline de integración contínua, que se han limpiado estos issues encontrados por **Sonar Cloud**

<img width="924" alt="chore micro-optimizaciones #104" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/9b492eed-4d3d-4d4f-a6d1-5f6e1a320620">
<br>
<br>
Para los nuevos PRs revisamos la consola de Sonar Cloud y anticipamos posibles errores que puedan encontrarse:

<img width="1363" alt="Screenshot 2024-05-12 at 12 52 09 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/00e625c4-865d-4132-b389-c3af483f86c5">

<br>
<br>
Finalmente se revisan limpian los issues del PR para que pueda ser mezclado en develop:

<img width="1341" alt="Featurehu03 #102" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/8edb6231-be14-449c-a8bc-f2f865f3577c">
<br>
<br>
Como complemento a Sonar Cloud, también se utilizó Android Lint mediante la opción de code inspect y code analysis, encontrándose algunos issues adicionales también asociados a prácticas de código, y declaraciones no usadas.

<img width="1317" alt="Screenshot 2024-05-12 at 1 09 54 PM" src="https://github.com/MISW-4203-Apps-moviles/Proyecto-apps-moviles/assets/142249468/fe3009c9-9815-4da1-9ec0-6cfa4581aaf8">





