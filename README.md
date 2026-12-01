#DEVOPS-ROBOT-DEMO

Autor: Iker Rodríguez González
Asignatura: DevSecOps en sistemas autónomos
Objetivo: Este repositorio tiene como objetivo familiarizarme con GitHub, GitHub Actions y la integración continua.

#Fase1  
¿Qué ocurre exactamente en el valor límite de 0.5 metros?
La función de vuelve false ya que nuestra comprobación pregunta por distancia mayor que 5, no mayor o igual.

#Fase2  
Enlace a ejecución correcta: https://github.com/IkerRG1/devops-robot-demo/actions/runs/46696585626
¿Qué evento dispara el pipeline? ¿Qué ocurriría si se modifica el código sin ejecutar las pruebas
localmente?
El pipeline lo dispara tanto un push como un pull. Si no se ejecutan en local una vez se haga el push Github Actions se encargará de lanzarlas.

#Fase3  
¿Qué pruebas fallaron?
Fallaron 'test_unsafe_distance()' y 'test_boundary_distance()' porque los valores de las pruebas son mayores que el nuevo valor de distancia, 0.1.