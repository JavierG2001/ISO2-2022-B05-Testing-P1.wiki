## 1. Acciones perfectivas y correctivas detectadas.

Tras la ejecución y consulta de los análisis generados por las herramientas PMD, FindBugs y Checkstyle, pudimos hacer una síntesis de posibles mejoras a implementar en el proyecto. Estas permiten clasificarse en correctivas (objetivo: localizar y eliminar defectos que potencialmente pueden causar fallos) o perfectivas (objetivo: mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software).

### acciones correctivas
Se ha detectado que se podrían realizar las siguientes modificaciones correctivas
#### 1. Al no estar declaradas como final ambas clases, se puede heredar de estas y sobreescribir sus métodos, sin haber una documentación correcta de cómo hacerlo de modo seguro.
#### 2. Asignar los números mágicos (valores numéricos literales) a nuevas variables
#### 3. Cambio en la asignación sucesiva sin uso intermedio de la variable "bisiesto" en el método es_bisiesto()

### acciones preventivas
#### 1.Renombrar el nombre del paquete, utilizando caracteres estándar como ^[a-z]+(.[a-z][a-z0-9])$
#### 2.Acortar líneas con una longitud superior a 80 caracteres, como sería el caso de la línea 17.
#### 3.Renombrar el método es_bisiesto(), para evitar que tenga el carácter "_"
#### 4.Documentar las clases y métodos del proyecto.
#### 5.introducir espacios en blanco entre carácteres como "," o "=="

## 2. Análisis exploratorio del impacto de cada uno de los posibles cambios.

## 3. Criterio de prioridad para determinar el orden en el que deben abordarse los cambios.

## 4. Análisis de viabilidad de los posibles cambios.

## 5. Asignación a cada desarrollador de las tareas que suponen los cambios previstos.

## 6. Plan de mantenimiento.

## 7. Aprobación del plan de mantenimiento.

## 8. Informe de ejecución del plan de mantenimiento.

## 9. Valoración del resultado de los cambios.

## 10. Comparativa entre el estado inicial y final.