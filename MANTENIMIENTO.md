## 1. Acciones perfectivas y correctivas detectadas.

Tras la ejecución y consulta de los análisis generados por las herramientas PMD, FindBugs y Checkstyle, pudimos hacer una síntesis de posibles mejoras a implementar en el proyecto. Estas permiten clasificarse en correctivas (objetivo: localizar y eliminar defectos que potencialmente pueden causar fallos) o perfectivas (objetivo: mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software).

### acciones correctivas
Se ha detectado que se podrían realizar las siguientes modificaciones correctivas
#### 1. Al no estar declaradas como final ambas clases, se puede heredar de estas y sobreescribir sus métodos, sin haber una documentación correcta de cómo hacerlo de modo seguro.
#### 2. Asignar los números mágicos (valores numéricos literales) a nuevas variables
#### 3. Cambio en la asignación sucesiva sin uso intermedio de la variable "bisiesto" en el método es_bisiesto() **RECHAZAR**
#### 4. Poner llaves en todas las sentencias if y else, aunque contengan una única línea de código **RECHAZAR**
#### 5.introducir espacios en blanco entre carácteres como "," o "=="
#### 6. Asignar los números mágicos (valores numéricos literales) a nuevas variables, en método es_bisiesto()

### acciones perfectivas
#### 1.Renombrar el nombre del paquete, utilizando caracteres estándar como ^[a-z]+(.[a-z][a-z0-9])$ **RECHAZAR**
#### 2.Acortar líneas con una longitud superior a 80 caracteres, como sería el caso de la línea 17.
#### 3.Renombrar el método es_bisiesto(), para evitar que tenga el carácter "_"
#### 4.Documentar las clases y métodos del proyecto. **RECHAZAR**
#### 5.Emplear modificador **final** cuando se nos aconseje.

## 2. Análisis exploratorio del impacto de cada uno de los posibles cambios.
Los cambios correctivos, son los más importantes y con mayor impacto, ya que nos permiten optimizar el código para poder evitar futuros errores.
Mientras que los cambios preventivos, nos van a permitir obtener un código más limpio, lo cual permitirá que este sea más legible y por consecuente,
su grado de mantenibilidad aumentará considerablemente.

## 3. Criterio de prioridad para determinar el orden en el que deben abordarse los cambios.
Se ha decidido, que los cambios correctivos y aquellos que puedan prevenir al programador y/o desarrollador, de cometer defectos que puedan ocasionar fallos en el programa. Posteriormente se tomarán en cuenta, aquellas modificaciones que permitan optimizar el código, para que este quede más limpio y legible y eso aleje la posibilidad de introducir nuevos defectos en este.

## 4. Análisis de viabilidad de los posibles cambios.
Se ha rechazado realizar el cambio relacionado a la asignación de la variable bisiesto, ya que la solución a esto, sería incorporar múltiples return en el método es_bisiesto(), lo cual como ya es sabido, no es una buena práctica de programación, que solo perjudicaría a nuestro código.
También se rechaza el incorporar las llaves a los if de una linea de código, ya que esto supone una mayor claridad y compactación del código.

Por otro lado, se rechaza cambiar el nombre del paquete, ya que esto iría en contra de la nomenclatura usada en el desarrollo del proyecto. Así cómo documentar las clases y métodos, dado que son tan triviales que esto no aportaría nada y solo nos restaría tiempo.

## 5. Asignación a cada desarrollador de las tareas que suponen los cambios previstos.
Javier González se encargará de los cambios correctivos, mientras que Laura Fernández se hará responsable de los cambios perfectivos.

## 6. Plan de mantenimiento.
De acorde a lo anteriormente dicho, se harán primero los cambios correctivos y luego los perfectivos

## 7. Aprobación del plan de mantenimiento.
El plan de mantenimiento ha sido aprobado el 22/12/2022

## 8. Informe de ejecución del plan de mantenimiento.
Se ha creado una rama llamada mantenimiento la cual contiene otras ramas denominadas issues las cuales contienen el antes y después de los cambios realizados.

## 9. Valoración del resultado de los cambios.
### Issue 1
Antes:
![antes cambio final clase1](https://user-images.githubusercontent.com/114874012/209133725-0a83fb71-43a4-4f74-9cea-ab2367efbcc3.PNG)
![antes cambio final clase2](https://user-images.githubusercontent.com/114874012/209133741-c4a824af-3e2a-4cad-af2f-f7f6d3411538.PNG)
Después:
Las advertencias anteriormente mostradas han desaparecido

### Issue 2
Antes:
![antes cambio magic number](https://user-images.githubusercontent.com/114874012/209133887-b938a87e-e9aa-44ec-a7b5-6dcd37ab7343.PNG)
Después:

![despues magic numbers](https://user-images.githubusercontent.com/114874012/209133930-156a0f9b-70ce-4e85-a828-8536ffcc5f7f.PNG)

### Issue 3
Antes:
![antes cambio espacios1](https://user-images.githubusercontent.com/114874012/209134026-92d026e0-14de-4ed9-9813-9fa0e66452ab.PNG)
![antes cambio espacios2](https://user-images.githubusercontent.com/114874012/209134033-62a54749-8df9-4d12-a2ab-0d4d9c10c266.PNG)
Después:
Las advertencias anteriormente mostradas han desaparecido

### Issue 4
Antes:
![image](https://user-images.githubusercontent.com/92792838/209174155-5d0a1b08-56aa-4c61-a573-82267a2e41d7.png)
![image](https://user-images.githubusercontent.com/92792838/209175222-89b32d47-035f-4d8f-a42e-589a94fdba0e.png)

Después: Los errores han desaparecido.

### Issue 5
Antes:
![image](https://user-images.githubusercontent.com/92792838/209176478-2a429128-a6e5-4d27-a0da-e5bdfa740274.png)
![image](https://user-images.githubusercontent.com/92792838/209176765-8b6717da-4bea-4c6c-ad6d-7e5e6923eeac.png)
![image](https://user-images.githubusercontent.com/92792838/209176853-f93320f2-8119-41b1-8ef2-cb8d14520cd5.png)

Después: 
Los errores han desaparecido.

## 10. Comparativa entre el estado inicial y final.
Tras realizar los cambios como La no declaración como final de ambas clases, asignar números mágicos, la introducción de espacios en blanco...
Ya que no fueron rechazados hemos conseguido disminuir el número de errores.
Antes:
![image](https://user-images.githubusercontent.com/92792838/209179597-323fdb07-1fd3-4b69-aa24-10f541404f4b.png)
Después:
![image](https://user-images.githubusercontent.com/92792838/209178836-3d264a78-543a-45f5-b11b-0ffbde0cab84.png)

Respecto a la checkstyle, conseguimos reducir una gran parte de los errores.

