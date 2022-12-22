## 1) CÓDIGO CORRESPONDIENTE AL MÉTODO
![captura bisiesto testing1](https://user-images.githubusercontent.com/114874012/208985195-df1bf93c-c8e6-4536-b39f-60482bbaf20a.PNG)
![caputa bisiesto 2](https://user-images.githubusercontent.com/114874012/208985222-67ce7218-51c6-4783-8f31-c3d8ac30ed04.PNG)
![captura bisiesto 3](https://user-images.githubusercontent.com/114874012/208985234-591b9a2f-1918-4bbb-bd13-9aa35b71143e.PNG)


## 2) IDENTIFICACIÓN DE LAS VARIABLES QUE SE DEBEN TENER EN CUENTA PARA PROBAR EL MÉTODO DE INTERÉS

Se deben de tener en cuenta las siguientes variables:
*	Anio [0, +inf) Indica el año que se quiere analizar
*	Mes [01,12], Indica el mes de la fecha a consultar
*	Día [1, 31]
*	Bisiesto (true, false), true para cuando el año de la fecha si es bisiesto y false para cuando no lo es.

## 3) IDENTIFICACIÓN DE LOS VALORES DE PRUEBAS PARA CADA UNA DE LAS VARIABLES ANTERIORES.

![image](https://user-images.githubusercontent.com/92792838/208686368-6f4f0fb7-e9f1-4bf0-b46b-92ca7dc407b2.png)

## 4) NÚMERO MÁXIMO DE CASOS DE PRUEBAS CON LOS VALORES DE PRUEBA ACORDADOS.

El número máximo de casos de prueba es el producto cartesiano de 11^4, 14.641 casos.

## 5) CONJUNTO DE CASOS DE PRUEBAS QUE CUMPLEN CON EACH USE.

![image](https://user-images.githubusercontent.com/92792838/208686635-e63d2688-b3f0-4d6c-b2f4-54cb5897966b.png)

## 6) CONJUNTOS DE PRUEBAS PARA ALCANZAR COBERTURA PAIRWAISE.


Anio | Mes | Día | Bisiesto
-- | -- | -- | --
250 | 08 | 18 | True
250 | 09 | 22 | False
250 | 12 | 25 | False
250 | 0 | 2 | False
250 | 12 | 7 | False
250 | 01 | 14 | True
250 | 04 | 0 | False
250 | 05 | 13 | Error
1224 | 05 | 18 | False
1224 | 08 | 22 | False
1224 | 09 | 25 | False
1224 | 0 | 7 | True
1224 | 12 | 14 | False
1224 | 01 | 0 | Error
1224 | 04 | 13 | False
1224 | 05 | 2 | True
1476 | 05 | 22 | False
1476 | 08 | 25 | False
1476 | 09 | 2 | True
1476 | 0 | 14 | Error
1476 | 12 | 0 | False
1476 | 01 | 13 | True
1476 | 05 | 7 | True
1476 | 04 | 18 | False
1604 | 08 | 2 | False
1604 | 09 | 7 | Error
1604 | 0 | 0 | True
1604 | 12 | 13 | True
1604 | 05 | 14 | False
1604 | 01 | 18 | False
1604 | 04 | 22 | False
1604 | 05 | 25 | True
1809 | 09 | 14 | True
1809 | 12 | 0 | True
1809 | 0 | 13 | True
1809 | 05 | 18 | False
1809 | 01 | 22 | True
1809 | 04 | 25 | False
1809 | 05 | 2 | Error
1809 | 08 | 7 | False
1997 | 12 | 13 | False
1997 | 0 | 2 | False
1997 | 04 | 18 | True
1997 | 05 | 22 | False
1997 | 01 | 25 | Error
1997 | 05 | 7 | True
1997 | 08 | 14 | True
1997 | 09 | 0 | True
2001 | 0 | 7 | False
2001 | 01 | 18 | False
2001 | 04 | 22 | Error
2001 | 05 | 25 | False
2001 | 01 | 2 | True
2001 | 05 | 14 | True
2001 | 08 | 0 | False
2001 | 09 | 13 | False
2001 | 12 | 2 | False
2006 | 12 | 18 | False
2006 | 01 | 22 | False
2006 | 04 | 25 | True
2006 | 01 | 7 | True
2006 | 04 | 14 | False
2006 | 05 | 0 | False
2006 | 08 | 13 | False
2006 | 09 | 2 | False
2006 | 0 | 14 | False
2020 | 01 | 25 | True
2020 | 04 | 2 | True
2020 | 04 | 0 | False
2020 | 05 | 13 | False
2020 | 08 | 2 | True
2020 | 09 | 7 | False
2020 | 12 | 14 | True
2020 | 0 | 18 | False
2020 | 12 | 22 | True
2607 | 04 | 7 | False
2607 | 05 | 14 | False
2607 | 01 | 0 | False
2607 | 04 | 13 | True
2607 | 05 | 2 | False
2607 | 08 | 7 | Error
2607 | 09 | 14 | False
2607 | 12 | 18 | True
2607 | 0 | 22 | True
2607 | 12 | 25 | True
2607 | 01 | 2 | False
-1 | 05 | 0 | Error
-1 | 01 | 13 | Error
-1 | 04 | 2 | Error
-1 | 05 | 7 | Error
-1 | 08 | 14 | Error
-1 | 09 | 18 | Error
-1 | 12 | 22 | Error
-1 | 0 | 25 | Error
-1 | 12 | 2 | Error
-1 | 01 | 7  | Error
-1 | 04 | 14 | Error

## 7) COBERTURA DE DECISIONES.

Primera decisión (comprobación datos en el constructor)

A | B | C | A OR B OR C
-- | -- | -- | --
0 | 0 | 0 | 0
0 | 0 | 1 | 1
0 | 1 | 0 | 1
0 | 1 | 1 | 1
1 | 0 | 0 | 1
1 | 0 | 1 | 1
1 | 1 | 0 | 1
1 | 1 | 1 | 1

Segunda decisión

A | B | B’ | A AND B’
-- | -- | -- | --
0 | 0 | 1 | 0
0 | 1 | 0 | 0
1 | 0 | 1 | 1
1 | 1 | 0 | 0

Tercera decisión

A | B | C | A AND B AND C
-- | -- | -- | --
0 | 0 | 0 | 0
0 | 0 | 1 | 0
0 | 1 | 0 | 0
0 | 1 | 1 | 0
1 | 0 | 0 | 0
1 | 0 | 1 | 0
1 | 1 | 0 | 0
1 | 1 | 1 | 1

## 8) COBERTURA MC/DC.

Primera decisión (comprobación datos en el constructor)

![image](https://user-images.githubusercontent.com/92792838/208781503-e7df9357-3547-49fa-9c81-e4bc7734c3ef.png)

Segunda decisión

![image](https://user-images.githubusercontent.com/92792838/208781422-40df8861-722d-4ad3-bb66-3ab726f78ee8.png)

Tercera decisión
![image](https://user-images.githubusercontent.com/92792838/208781367-16d69e1f-4a01-46ff-9077-fb9b2f7dd305.png)

Podemos apreciar como se satisface la cobertura MC/DC en todas las decisiones, ya que en todas ellas hay al menos una combinación, en el que el valor de todas las variables es determinante para cambiar el resultado final.

## 9) COMENTE LOS RESULTADOS DEL NÚMERO DE LOS CASOS DE PRUEBAS CONSEGUIDOS EN LOS APARTADOS 4, 5 Y 6 ¿QUÉ PODRÍA DECIRSE ALGO DE LA COBERTURA ALCANZADA?

Como comentamos anteriormente se podrían realizar alrededor de 14.600 casos distintos con los valores asignados. 
Al ser imposible realizar esos numerosos casos, llevamos al cabo la cobertura each use y pairwise, para conseguir un análisis de los resultados con los datos asignados.
Estos tipos de cobertura no son del todo fiable aunque contengan menos casos, pero realizar los 14.600 casos no nos asegurarían que no se produjeran numerosos fallos.


