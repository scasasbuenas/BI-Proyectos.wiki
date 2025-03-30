# Video de explicación front

Enlace a video [aquí](https://uniandes-my.sharepoint.com/personal/s_casasbuenas_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fs%5Fcasasbuenas%5Funiandes%5Fedu%5Fco%2FDocuments%2FGrabaciones%2FLlamada%20con%20Juan%20y%201%20m%C3%A1s%2D20250329%5F200600%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E7b648e04%2Da5f7%2D4c47%2D87d2%2D9310b04e422e)aquí

# ¿Cómo revisar el proyecto?

En la wiki está la documentación por sección desarrollada. 

### **Ejecución de código:** 
**1. Correr back:** Para correr el back hay que abrir una terminal desde el proyecto y llegar al siguiente path: BI-Proyectos\proyecto1\parte2\back\api. Cuando se esté en el path se debe de correr el siguiente comando: python -m uvicorn main:app --reload. En caso de tener errores se debe de correr este comando antes del anterior: pip install fastapi --force.

**2. Correr el front:** Para correr el front se debe de abrir una terminal nueva y llegar al siguiente path: BI-Proyectos\proyecto1\parte2\deception. Cuando se esté en el path especificado se debe de correr el siguiente comando: npm start. En caso de tener errores se debe de correr este comando antes del anterior: npm install.

## Sección 1
### 1. Selección del Modelo

Durante la primera etapa del proyecto se evaluaron múltiples algoritmos de clasificación. Se seleccionó Regresión Logística como modelo final debido a que presentó los mejores resultados en métricas como accuracy, recall, f1-score y tiempo de entrenamiento.

---

### 2. Diseño del Pipeline

Para implementar un pipeline robusto y reutilizable, se crearon tres clases, cada una encargada de una etapa crítica en el procesamiento de datos. Estas clases se encuentran en el archivo `Prepipe.py`, ubicado en el path `proyecto1/parte2/back/Pipeline`.

---

### 3. Preprocesamiento de Texto (`Clean`)

La clase `Clean` realiza una limpieza del texto en las columnas Titulo y Descripcion. Las transformaciones aplicadas incluyen:

- Eliminación de caracteres no ASCII.
- Conversión de texto a minúsculas.
- Eliminación de signos de puntuación y números.
- Remoción de stopwords en español.
- Tokenización mediante `RegexpTokenizer`.
- Aplicación de **stemming** y **lemmatización** para normalización de palabras.

El resultado de esta clase son dos nuevas columnas: `Titulo_Normalizado` y `Descripcion_Normalizada`.

---

### 4. Vectorización de Texto (`Vectorize`)

La clase `Vectorize` convierte el texto normalizado en representaciones numéricas usando el método TF-IDF. Se utilizan dos vectorizadores separados: uno para el título y otro para la descripción. Ambas representaciones se combinan con hstack, generando una matriz dispersa optimizada para el entrenamiento de modelos.

---

### 5. Entrenamiento del Modelo (Model)

La clase Model entrena el clasificador de regresión logística. Se realiza una partición de los datos con train_test_split (80% entrenamiento, 20% prueba), y se ajusta el modelo con los vectores generados. Posteriormente, se calculan las métricas de desempeño:

- Matriz de confusión.
- Accuracy.
- F1-score.
- Precision.
- Recall.
- Reporte de clasificación completo.

---

### 6. Construcción del Pipeline

El archivo `Pipeline.py` importa las tres clases anteriores, carga el dataset fake_news_spanish.csv, selecciona las columnas relevantes y ejecuta el pipeline completo. Finalmente, el modelo entrenado se guarda en el archivo `model.joblib` dentro de la carpeta `assets` utilizando joblib.

## Sección 2

### Usuarios finales

Los usuarios finales son los integrantes del grupo académico que quiere determinar que noticias son falsas y los factores que influyen en la veracidad de una noticia. Asimismo, una persona común que quiere saber si las noticas que lee son falsas o verdaderas es un usuario final. La aplicación sirve para que los académicos puedan enfocarse realizar otras herramientas para detectar noticias falsas, y a su vez sirve como herramienta para esto mismo. Esto hace que el proceso se automatice, y la persona no tenga que revisar cada notica manualmente para revisar si el verdadera. Esto le ayuda muchísimo al usuario brindándole seguridad de que las noticias que está leyendo verdaderas y le ahorra el tiempo de filtrar manualmente las noticias falsas.

### Preguntas

¿Qué recursos informáticos requiere para entrenar, ejecutar, persistir el modelo analítico y desplegar la aplicación? 

El usuario final solo requiere de un navegador web. Por otro lado, el programador tiene que tener el archivo .joblib del modelo, la API en FastAPI desplegada y el front desplegado con React.

¿Cómo se integrará la aplicación construida a la organización, estará conectada con algún proceso del negocio o cómo se pondrá a disposición del
usuario final? 

Dado que la organización del grupo de academicos no tiene procesos establecidos, y solo se enfoca en el desarrollo de la herramienta, no se integra a la organización directamente. Sin embargo, para el usuario final, solo se tiene que desplegar el API y el front de forma que el usuario final solo tenga que ingresar la URL a su navegador para usar la heramienta. La herramienta puede ser usada como apoyo para el grupo de academicos al momento de análisar la veracidad de cualquier noticia.

¿Qué riesgos tiene para el usuario final usar la aplicación construida?


## Sección 3

###Validación de Resultados: 

Para validar el funcionamiento de la aplicación y probar la facilidad de uso de la aplicación, se realizó una encuesta a 8 personas que utilizaron la aplicación. Estos fueron los resultados: 

![pregunta 1](https://github.com/MrRobot138/temporalll/blob/703a98df8eb73c4857453e1d9301a9deb4d1f626/image_2025-03-29_183430809.png)
![pregunta 2](https://github.com/MrRobot138/temporalll/blob/703a98df8eb73c4857453e1d9301a9deb4d1f626/image_2025-03-29_183447791.png)
![pregunta 3](https://github.com/MrRobot138/temporalll/blob/703a98df8eb73c4857453e1d9301a9deb4d1f626/image_2025-03-29_183507677.png)
![pregunta 4](https://github.com/MrRobot138/temporalll/blob/703a98df8eb73c4857453e1d9301a9deb4d1f626/image_2025-03-29_183521737.png)

Los resultados muestran que en general, la aplicación es fácil de usar, entender y provee valor al usuario, dando una predicción buena para cada usuario. Se evidencia también que por lo general los usuarios estuvieron satisfechos con la aplicación y se les proveyó valor con el algoritmo predictivo y la facilidad de uso. 

## Sección 4 - Trabajo en Equipo

### Integrantes
Santiago Casasbuenas - 202214932  
Manuel Gomez - 202020415  
Juan Pablo Castro - 202222086  

### Repartición de los 100 puntos entre los integrantes
La distribución de los 100 puntos se basa en el compromiso en la ejecución del proyecto, la calidad de la contribución, el cumplimiento de los compromisos adquiridos y la participación equitativa en el trabajo del grupo.

- **Santiago Casasbuenas**: 33 puntos  
- **Manuel Gomez**: 34 puntos  
- **Juan Pablo Castro**: 33 puntos  

### Puntos a mejorar para la siguiente entrega:
1. **Mejor comunicación**: Asegurar reuniones periódicas y uso efectivo de herramientas colaborativas.    
2. **Mayor anticipación en entregables**: Evitar dejar tareas críticas para último momento.
3. **Priorización de tareas**: Priorizar las tareas críticas al inicio para buscar ayuda en caso de ser necesario.  
 

### Roles

#### Líder de Proyecto e Ingeniero de datos
**Manuel Gomez**

#### Ingeniero de software responsable del diseño de la aplicación y resultados
**Juan Pablo Castro**

#### Ingeniero de software responsable de desarrollar la aplicación fina
**Santiago Casasbuenas**    


  
### Tareas realizadas  
Para esta entrega se entregaron partes críticas a cada miembro del equipo. Manuel Gómez generó el Pipeline para usarlo en la API, Juan Pablo Castro se encargó de la construcción del API y Santiago Casasbuenas realizó el front end de la aplicación. Para controlar la calidad del trabajo cada miembro del equipo verificó el trabajo hecho por otro integrante.
 
#### Tiempo dedicado  
 **1. Creación de Pipeline:** La creación del Pipeline y las pruebas relacionadas al funcionamiento de este fue lo que más tomó tiempo para esta entrega. Para esta fase del proyecto se le dedicó unas 10 horas, 4 de las cuales fueron en reuniones de equipo para resolver problemas y realizar pruebas.

**2. Implementación de API:** Para la creación del API se dedicaron 3 horas.

**3. Desarrollo del Front:** El desarrollo del front fueron 4 horas.

#### Retos enfrentados en el proyecto
A lo largo del proyecto se encontraron 2 retos principales.
**1. Implementación del pipeline:** Este fue el problema principal que se encontró. Al desarrollar el pipeline se encontraron problemas en la automatización del modelo, surgiendo errores en las rutas de los archivos y en las pruebas del pipeline.
**2. Conexión del API con el front:** A la hora de probar el API con el front, se encontraron problemas en los tipos de datos que se recibían y en los resultados finales.

#### Formas planteadas para resolver los retos 
Para ambos problemas se hizo una reunión con los integrantes del equipo para revisar los errores en conjunto, plantear soluciones y hacer pruebas. Al final de las reuniones se logró resolver dichos problemas y se pudo seguir con el trabajo. 

#### Algoritmo trabajado 
Basado en los resultados de la primera etapa se usó el algoritmo de Regresión logistica ya que este tuvo los mejores resultados con respecto a Accuracy, recall, f1 score y tiempo de entrenamiento. Para pasar este algoritmo al pipeline se crearon 3 clases, cada una cumpliendo un paso crítico en el entrenamiento del modelo. La primera clase hace toda la preparación de los datos incluyendo: remover los caracteres no ASCII, convertir a minuscula todo, remover signos de puntuación, remover numeros, remover las stopwords en español, realizar la lemantización y tokenización. La segunda clase se encarga de vectorizar los tokens con el método de TF-IDF. La última clase se encarga del entrenamineto del modelo. Este archivo es Prepipe.py y se encuentra en el path proyecto1/parte2/back/api

 
  
