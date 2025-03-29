# ¿Cómo revisar el proyecto?

## Sección 1

## Sección 2

## Sección 3

## Sección 4 - Trabajo en Equipo

## Integrantes
Santiago Casasbuenas - 202214932  
Manuel Gomez - 202020415  
Juan Pablo Castro - 202222086  

## Repartición de los 100 puntos entre los integrantes
La distribución de los 100 puntos se basa en el compromiso en la ejecución del proyecto, la calidad de la contribución, el cumplimiento de los compromisos adquiridos y la participación equitativa en el trabajo del grupo.

- **Santiago Casasbuenas**: 33 puntos  
- **Manuel Gomez**: 34 puntos  
- **Juan Pablo Castro**: 33 puntos  

### Puntos a mejorar para la siguiente entrega:
1. **Mejor comunicación**: Asegurar reuniones periódicas y uso efectivo de herramientas colaborativas.    
2. **Mayor anticipación en entregables**: Evitar dejar tareas críticas para último momento.
3. **Priorización de tareas**: Priorizar las tareas críticas al inicio para buscar ayuda en caso de ser necesario.  
 

## Roles

### Líder de Proyecto e Ingeniero de datos
**Manuel Gomez**

### Ingeniero de software responsable del diseño de la aplicación y resultados
**Juan Pablo Castro**

### Ingeniero de software responsable de desarrollar la aplicación fina
**Santiago Casasbuenas**    


  
## Tareas realizadas  
Para esta entrega se entregaron partes críticas a cada miembro del equipo. Manuel Gómez generó el Pipeline para usarlo en la API, Juan Pablo Castro se encargó de la construcción del API y Santiago Casasbuenas realizó el front end de la aplicación. Para controlar la calidad del trabajo cada miembro del equipo verificó el trabajo hecho por otro integrante.
 
### Tiempo dedicado  
 **1. Creación de Pipeline:** La creación del Pipeline y las pruebas relacionadas al funcionamiento de este fue lo que más tomó tiempo para esta entrega. Para esta fase del proyecto se le dedicó unas 10 horas, 4 de las cuales fueron en reuniones de equipo para resolver problemas y realizar pruebas.

**2. Implementación de API:** Para la creación del API se dedicaron 3 horas.

**3. Desarrollo del Front:** El desarrollo del front fueron 4 horas.

### Retos enfrentados en el proyecto
A lo largo del proyecto se encontraron 2 retos principales.
**1. Implementación del pipeline:** Este fue el problema principal que se encontró. Al desarrollar el pipeline se encontraron problemas en la automatización del modelo, surgiendo errores en las rutas de los archivos y en las pruebas del pipeline.
**2. Conexión del API con el front:** A la hora de probar el API con el front, se encontraron problemas en los tipos de datos que se recibían y en los resultados finales.

### Formas planteadas para resolver los retos 
Para ambos problemas se hizo una reunión con los integrantes del equipo para revisar los errores en conjunto, plantear soluciones y hacer pruebas. Al final de las reuniones se logró resolver dichos problemas y se pudo seguir con el trabajo. 

### Algoritmo trabajado 
Basado en los resultados de la primera etapa se usó el algoritmo de Regresión logistica ya que este tuvo los mejores resultados con respecto a Accuracy, recall, f1 score y tiempo de entrenamiento. Para pasar este algoritmo al pipeline se crearon 3 clases, cada una cumpliendo un paso crítico en el entrenamiento del modelo. La primera clase hace toda la preparación de los datos incluyendo: remover los caracteres no ASCII, convertir a minuscula todo, remover signos de puntuación, remover numeros, remover las stopwords en español, realizar la lemantización y tokenización. La segunda clase se encarga de vectorizar los tokens con el método de TF-IDF. La última clase se encarga del entrenamineto del modelo. Este archivo es Prepipe.py y se encuentra en el path proyecto1/parte2/back/api

 
  
