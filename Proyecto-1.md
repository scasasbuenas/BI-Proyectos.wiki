# Información de Trabajo en Equipo

## Integrantes
Santiago Casasbuenas - 202214932  
Manuel Gomez - 202020415  
Juan Pablo Castro - 202222086  

## Repartición de los 100 puntos entre los integrantes
La distribución de los 100 puntos se basa en el compromiso en la ejecución del proyecto, la calidad de la contribución, el cumplimiento de los compromisos adquiridos y la participación equitativa en el trabajo del grupo.

- **Santiago Casasbuenas**: 34 puntos  
- **Manuel Gomez**: 33 puntos  
- **Juan Pablo Castro**: 33 puntos  

### Puntos a mejorar para la siguiente entrega:
1. **Mejor comunicación**: Asegurar reuniones periódicas y uso efectivo de herramientas colaborativas.  
2. **Distribución equitativa del trabajo**: Verificar que la carga de trabajo sea justa y equilibrada.  
3. **Mayor anticipación en entregables**: Evitar dejar tareas críticas para último momento.  
 

## Roles

### Líder de Proyecto
**Santiago Casasbuenas**  
Está a cargo de la gestión del proyecto. Define las fechas de reuniones, pre-entregables del grupo y verifica las asignaciones de tareas para que la carga sea equitativa y se cubra la totalidad de los entregables. Se encarga de subir la entrega del grupo. Si no hay consenso sobre algunas decisiones, tiene la última palabra.  

### Líder de Datos
**Manuel Gomez**  
Se encarga de gestionar los datos que se van a usar en el proyecto y de las asignaciones de tareas sobre datos. Debe dejarlos disponibles para todo el grupo y garantizar la entrega en el repositorio de git.  

### Líder de Analítica
**Juan Pablo Castro**  
Se encarga de gestionar las tareas de analítica del grupo. Se encarga de verificar que los entregables cumplen con los estándares de análisis y que se tiene el “mejor modelo” según las restricciones existentes.

  
- Roles y tareas realizadas  
  - Aunque se asignaron roles específicos (Líder de Proyecto, Líder de Datos y Líder de Analítica), todos los integrantes participaron activamente en cada etapa del proyecto.  
  - Santiago Casasbuenas (Líder de Proyecto)  
    - Coordinó reuniones y estableció plazos de entrega.  
    - Supervisó la integración de los modelos y revisó la documentación final.  
  - Manuel Gómez (Líder de Datos)  
    - Gestionó la limpieza y preprocesamiento de los datos.  
    - Se encargó de preparar el conjunto de datos para el entrenamiento de los modelos.  
  - Juan Pablo Castro (Líder de Analítica)  
    - Implementó y optimizó los modelos de Machine Learning.  
    - Evaluó métricas y realizó ajustes en los umbrales de clasificación.  

- Tiempo dedicado  
  - Preprocesamiento de datos: Aproximadamente 10 horas distribuidas entre todos los integrantes.  
  - Entrenamiento y evaluación de modelos: 15 horas en total, incluyendo ajustes de hiperparámetros y comparación de modelos.  
  - Análisis de resultados y documentación: 8 horas, considerando la redacción de reportes y la interpretación de métricas.  
  - Ajuste de umbral y optimización de métricas: 5 horas, con pruebas iterativas para encontrar el mejor balance entre precisión y recall.  

- Algoritmos trabajados  
  - Regresión Logística: Utilizado como modelo base para la clasificación binaria de noticias.  
  - Red Neuronal: Implementada con capas densas y activación ReLU, logrando un mejor rendimiento en la clasificación de noticias falsas.  
  - Árbol de Decisión: Utilizado para comparar interpretabilidad y rendimiento con los otros modelos.  

- Retos enfrentados en el proyecto  
  - Lematización de los datos  
    - Se presentaron problemas con la lematización, ya que algunos resultados generaban palabras sin sentido o mal transformadas.  
    - Fue necesario iterar varias veces sobre este proceso, probando diferentes librerías y configuraciones hasta lograr una transformación adecuada.  

- Formas planteadas para resolver los retos  
  - Se probaron diferentes herramientas para lematización, incluyendo spaCy y NLTK, ajustando configuraciones hasta obtener un preprocesamiento correcto.  
  - Se realizaron validaciones manuales sobre los datos preprocesados para asegurarnos de que las palabras obtenidas fueran las esperadas.  

- Uso de ChatGPT en el proceso  
  - Entrenamos un modelo específico para este proyecto, optimizando el rendimiento en la clasificación de noticias falsas.  
  - Nos ayudaste a corregir errores en la lematización, sugiriendo mejores enfoques y optimizando el preprocesamiento de texto.  
  - Asististe en la interpretación de métricas, ajustes de umbral y comparación entre los distintos modelos de aprendizaje automático.  
