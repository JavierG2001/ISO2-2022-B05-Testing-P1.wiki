## Resultados Jacoco
![resultado jacoco 1](https://user-images.githubusercontent.com/114874012/208987377-f3a99915-6a54-46e6-83b8-1f6cd94158e6.PNG)
![resultado jacoco 2](https://user-images.githubusercontent.com/114874012/208987407-34524276-a5a7-4b24-8817-661c5fe307ec.PNG)
![resultado jacoco 3](https://user-images.githubusercontent.com/114874012/208987421-f0bd6223-a29c-4f35-a9b1-f6e69037913b.PNG)

Podemos observar, que en la clase Fecha, la cobertura no es del 100%, esto se debe a que los métodos getMes() y getDia() no son invocados, al no ser
estos necesarios para nuestro código que verifica si un año es bisiesto o no.
Mientras que en la clase Problema1 podemos apreciar que existe una cobertura del 100%, no obstante, esto no sucede así con la cobertura de ramas, ya que
aunque sí que se accedió al código dentro de esos if, se hizo en unas pruebas en las cuales se esperaba una excepción (ver código Problema1Test)

## Resultados Surefire Report
![surefire 1](https://user-images.githubusercontent.com/114874012/208989192-27a9c350-f642-4236-91c6-7112f4891e45.PNG)
![surefire 2](https://user-images.githubusercontent.com/114874012/208989208-5349da78-2aa7-460a-ab79-3e42e8ee67f5.PNG)

## Informe breve a modo de resumen

Para obtener estos resultados, se han hecho test en los que se introducían valores válidos de fechas, en relación a los números negativos, cómo otros test en los que se metían valores menores que cero, para verificar que se lanzaban las debidas excepciones. No obstante cabe recalcar, que no ha habido fallos en los test, ya que en los casos en los que se probaba con valores incorrectos, el test estaba definido para que esperase que lanzase una excepción, ver código Problema1Test.