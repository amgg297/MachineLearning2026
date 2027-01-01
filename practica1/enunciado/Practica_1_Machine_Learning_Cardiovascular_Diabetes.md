Curso 26-27

## MACHINE LEARNING PRACTICA 1

Predicción Multiclase de Riesgo Cardiovascular en Población Adulta

## PARTE 1 OBLIGATORIA

## 1. PLANTEAMIENTO DEL PROBLEMA

Las enfermedades cardiovasculares continúan siendo una de las mayores amenazas para la salud pública global y una de las principales causas de morbimortalidad a nivel mundial. Para combatir este problema, la detección temprana y la estratificación precisa del nivel de riesgo individual son pilares esenciales que permiten aplicar intervenciones preventivas adaptadas a cada paciente y optimizar la gestión de los recursos en los sistemas de salud.

Conscientes de esta necesidad, el equipo médico e investigador del Hospital Morales Meseguer ha puesto en marcha un proyecto estratégico orientado al desarrollo de herramientas predictivas de vanguardia. La iniciativa nace con el objetivo de ofrecer una solución integral basada en datos clínicos que transforme la evaluación del riesgo cardiovascular en la práctica médica diaria, mejorando directamente el diagnóstico y el seguimiento del paciente. Para ello, el equipo médico pone a disposición de este proyecto una cohorte clínica con 2.254 registros de pacientes y 28 variables sociodemográficas, clínicas, analíticas y de estilo de vida para clasificar a los pacientes en tres niveles de riesgo cardiovascular (Clase 0: Bajo Riesgo, Clase 1: Riesgo Moderado y Clase 2: Alto Riesgo).

## 2. DESCRIPCIÓN DEL DATASET Y DICCIONARIO DE VARIABLES

El archivo de datos suministrado para este estudio es enfermedad_cardiovascular.csv. Consta de 28 atributos: 27 variables de entrada y 1 variable objetivo. A continuación, se detalla la definición técnica y el tipo de dato de cada una de las variables incluidas:

- edad (Numérico): Edad del paciente expresada en años cumplidos.

- presion_sistolica (Numérico): Presión arterial sistólica medida en reposo (mmHg).

- presion_diastolica (Numérico): Presión arterial diastólica medida en reposo (mmHg).

- colesterol_total (Numérico): Nivel de colesterol total en suero (mg/dL).

- colesterol_hdl (Numérico): Nivel de colesterol de alta densidad o 'colesterol bueno' (mg/dL).

- colesterol_ldl (Numérico): Nivel de colesterol de baja densidad o 'colesterol malo' (mg/dL).

- trigliceridos (Numérico): Concentración sérica de triglicéridos (mg/dL).

- glucosa_ayunas (Numérico): Nivel de glucosa en sangre tras ayuno nocturno (mg/dL).

- indice_masa_corporal (Numérico): Índice de masa corporal calculado como peso/talla² (kg/m²).


## Curso 26-27

- frecuencia_cardiaca_reposo (Numérico): Frecuencia cardíaca medida en reposo (latidos por minuto).

- horas_sueno_diarias (Numérico): Promedio de horas de descanso nocturno declaradas por día.

- consumo_alcohol_semanal (Numérico): Unidades de bebida estándar de alcohol consumidas semanalmente.

- anos_fumador (Numérico): Tiempo acumulado de exposición al tabaco expresado en años.

- proteina_c_reactiva (Numérico): Concentración de proteína C reactiva ultrasensible (mg/L).

- acido_urico (Numérico): Nivel sérico de ácido úrico (mg/dL).

- clearance_creatinina (Numérico): Tasa de filtrado glomerular / depuración de creatinina (mL/min).

- frecuencia_ejercicio_semanal (Numérico): Días a la semana con actividad física moderada o intensa.

- perimetro_cintura (Numérico): Circunferencia abdominal medida en centímetros.

- hemoglobina_glicosilada (Numérico): Porcentaje de hemoglobina glicosilada HbA1c en sangre (%).

- fumador_actual (Booleano): Indica el hábito tabáquico activo (1: Sí, 0: No).

- hipertension_previa (Booleano): Diagnóstico previo confirmado de hipertensión arterial (1: Sí, 0: No).

- diabetes_mellitus (Booleano): Diagnóstico previo de diabetes mellitus tipo 2 (1: Sí, 0: No).

- tratamiento_estatinas (Booleano): Uso habitual de fármacos hipolipemiantes / estatinas (1: Sí, 0: No).

- uso_antihipertensivos (Booleano): Uso habitual de medicamentos para el control presivo (1: Sí, 0: No).

- tipo_alimentacion (Nominal): Patrón dietético principal del paciente. Valores posibles: 'Mediterránea', 'Occidental', 'Vegetariana', 'Baja en carbohidratos'.

- nivel_actividad (Nominal): Grado habitual de actividad física diaria. Valores posibles: 'Sedentario', 'Ligeramente activo', 'Moderadamente activo', 'Muy activo'.

- antecedentes_familiares_tipo (Nominal): Presencia de eventos cardiovasculares en familiares de primer grado. Valores posibles: 'Ninguno', 'Materno', 'Paterno', 'Ambos'.

- riesgo_cardiovascular (Objetivo): Variable target de clasificación en 3 categorías (0: Bajo riesgo, 1: Riesgo moderado, 2: Alto riesgo).

## 3. TAREAS Y REQUISITOS OBLIGATORIOS

El trabajo debe cubrir rigurosamente las fases del proyecto. El equipo evaluador requerirá la resolución detallada de los siguientes apartados:


## 3.1. Análisis Exploratorio de Datos e Identificación de Problemáticas

El alumnado deberá realizar un análisis exploratorio exhaustivo del conjunto de datos para auditar su calidad e identificar todas las limitaciones o problemáticas presentes en las variables. Se requiere obligatoriamente:

- Análisis explícito e identificación de las problemáticas presentes en el dataset.

- Propuesta y aplicación de como mínimo tres soluciones o técnicas de preprocesamiento diseñadas específicamente para mitigar y resolver la/s problemática/s detectada/s. Se deben indicar la/s problemática/s detectada/s y explicar la metodología que se seguirá.

## 3.2. Diseño y Entrenamiento de Modelos

Se exige el entrenamiento y ajuste comparativo de un panel de como mínimo 5 algoritmos de clasificación donde se requiere obligatoriamente:

- Modelo Base (como mínimo, 2 modelos obligatorios): un clasificador básico o lineal.

- Modelos de Ensamble (como mínimo 3 modelos obligatorios): tres algoritmos basados en técnicas de ensamble de aprendizaje.

## 3.3. Estrategia de Evaluación y Métricas de Rendimiento

Para garantizar la validez científica y evitar el sobreajuste (overfitting), el alumnado deberá establecer un esquema de validación sólido, capaz de evaluar todas las combinaciones posibles entre los modelos de entrenamiento y las técnicas de preprocesamiento, a fin de abordar las diferentes problemáticas encontradas. Así se requiere:

- Esquemas de Validación: Establecer un esquema riguroso, justificar la partición de los datos utilizada y analizar los resultados.

- Métricas de Evaluación (Mínimo 3 métricas): Evaluar los modelos utilizando al menos 3 métricas de rendimiento. Se debe razonar, analítica y clínicamente, qué métrica es la más crítica para la toma de decisiones sanitarias y justificar por qué.

- Ajuste de hiperparámetros: Todos los modelos deben incluir un ajuste de hiperparámetros que justifique su elección.

## 3.4. Conclusiones

Se deberán obtener conclusiones claras, justificadas y razonadas sobre el mejor modelo de predicción. Este análisis podrá realizarse desde diferentes puntos de vista, siempre y cuando todos estén justificados en relación con el problema planteado. En estas conclusiones, sería interesante realizar una valoración tanto cualitativa como cuantitativa de los mejores modelos seleccionados, analizando aspectos como la complejidad, la interpretabilidad y/o la robustez.


Curso 26-27

## PARTE 2 OBLIGATORIA

## 1. PLANTEAMIENTO DEL PROBLEMA

La diabetes mellitus tipo 2 es una de las enfermedades crónicas más prevalentes del mundo y afecta aproximadamente a uno de cada siete adultos en España. Su verdadero impacto sanitario no procede tanto de la hiperglucemia en sí misma como de las complicaciones crónicas que aparecen tras años de evolución: la afectación de la retina, del riñón, de los nervios periféricos, del sistema cardiovascular y del hígado. Estas complicaciones son la principal causa de ceguera evitable, de entrada en diálisis y de amputación no traumática de miembros inferiores en población adulta, y concentran la mayor parte del gasto sanitario asociado a la enfermedad.

Un aspecto clínico fundamental es que estas complicaciones no son excluyentes entre sí: un mismo paciente puede no presentar ninguna, presentar una sola o acumular varias de forma simultánea, ya que comparten factores de riesgo (años de evolución, mal control glucémico, hipertensión, tabaquismo, obesidad) y mecanismos fisiopatológicos comunes como el daño microvascular. Además, muchas de ellas cursan de forma silenciosa durante años y se diagnostican tarde, porque las pruebas de cribado específicas (retinografía, ecografía hepática, exploración neurológica del pie) no siempre se realizan con la periodicidad recomendada.

Ante esta situación, el Servicio de Endocrinología y Nutrición del Morales Messeger, en colaboración con los centros de Atenciónha impulsado un proyecto para desarrollar una herramienta de cribado inteligente que, a partir de la información que ya se recoge de forma rutinaria en la consulta (datos demográficos, exploración física, analítica de sangre y orina, hábitos de vida y tratamiento farmacológico), sea capaz de estimar qué complicaciones crónicas presenta cada paciente. El objetivo asistencial es priorizar la derivación a las consultas especializadas (Oftalmología, Nefrología, Unidad de Pie Diabético, Cardiología y Digestivo) de aquellos pacientes con mayor probabilidad de tener cada complicación sin diagnosticar.

A diferencia de un problema de clasificación binaria o multiclase, en el que cada instancia pertenece a una única categoría, en este problema cada paciente tiene asociado un vector de cinco etiquetas binarias. Conviene tener presentes las siguientes características:

- Cada etiqueta indica la presencia (1) o ausencia (0) de una complicación crónica concreta, y las cinco se predicen de forma conjunta para cada paciente.

- Un paciente puede tener entre cero y cinco complicaciones simultáneamente; la combinación de etiquetas activas (por ejemplo, retinopatía y nefropatía a la vez) es en sí misma información clínicamente relevante.

- Las etiquetas no son independientes: existen relaciones de co-ocurrencia entre ellas (por ejemplo, las complicaciones microvasculares tienden a aparecer juntas), que pueden explotarse o no según la estrategia de modelado elegida.

- Las etiquetas proceden de los diagnósticos registrados en la historia clínica, por lo que reflejan la práctica asistencial real, con sus posibles infradiagnósticos y errores de codificación.


## Curso 26-27

- La prevalencia de cada complicación es distinta, por lo que el problema presenta un desbalance diferente en cada una de las etiquetas.

## 2. DESCRIPCIÓN DEL DATASET Y DICCIONARIO DE VARIABLES

El archivo de datos suministrado para este estudio es complicaciones_diabetes_t2.csv. Contiene 1536 registros correspondientes a pacientes adultos con diagnóstico de diabetes mellitus tipo 2 en seguimiento, y consta de 32 atributos: 27 variables de entrada y 5 variables de salida (etiquetas). Cada registro corresponde a la última visita de control del paciente. Los datos se han extraído de la historia clínica electrónica y no han sido depurados previamente, por lo que pueden reflejar las imperfecciones propias de un registro clínico real. A continuación, se detalla la definición técnica y el tipo de dato de cada una de las variables incluidas, agrupadas por su origen.

## Variables

- edad (Numérico): Edad del paciente expresada en años cumplidos en el momento de la visita.

- sexo (Nominal): Sexo biológico registrado del paciente. Valores esperados: 'Hombre', 'Mujer'.

- años_evolucion_diabetes (Numérico): Tiempo transcurrido desde el diagnóstico de la diabetes, expresado en años.

- indice_masa_corporal (Numérico): Índice de masa corporal calculado como peso/talla² (kg/m²).

- perimetro_cintura (Numérico): Circunferencia abdominal medida a la altura del ombligo, en centímetros; es un indicador de obesidad abdominal.

- presion_sistolica (Numérico): Presión arterial sistólica medida en consulta tras cinco minutos de reposo (mmHg).

- presion_diastolica (Numérico): Presión arterial diastólica medida en consulta tras cinco minutos de reposo (mmHg).

- frecuencia_cardiaca_reposo (Numérico): Frecuencia cardíaca en reposo, en latidos por minuto.

- hemoglobina_glicosilada (Numérico): Porcentaje de hemoglobina glicosilada HbA1c (%), que refleja el control glucémico medio de los últimos dos o tres meses. El objetivo terapéutico habitual se sitúa por debajo del 7 %.

- glucosa_ayunas (Numérico): Glucosa plasmática tras un ayuno nocturno de al menos ocho horas (mg/dL).

- colesterol_ldl (Numérico): Colesterol transportado por lipoproteínas de baja densidad o 'colesterol malo' (mg/dL).

- colesterol_hdl (Numérico): Colesterol transportado por lipoproteínas de alta densidad o 'colesterol bueno' (mg/dL).

- trigliceridos (Numérico): Concentración sérica de triglicéridos en ayunas (mg/dL).


## Curso 26-27

- filtrado_glomerular (Numérico): Filtrado glomerular estimado mediante la ecuación CKD-EPI a partir de la creatinina sérica (mL/min/1,73 m²). Valores inferiores a 60 indican una función renal disminuida.

- cociente_albumina_creatinina (Numérico): Cociente albúmina/creatinina en una muestra de orina aislada (mg/g). Valores por encima de 30 mg/g indican albuminuria, marcador precoz de daño renal.

- acido_urico (Numérico): Nivel sérico de ácido úrico (mg/dL).

- transaminasa_alt (Numérico): Alanina aminotransferasa (ALT/GPT), enzima hepática cuya elevación indica daño en el hígado (U/L).

- vitamina_b12 (Numérico): Concentración sérica de vitamina B12 o cobalamina (pg/mL). Su déficit es frecuente en tratamientos prolongados con metformina. Esta determinación no se solicita de forma sistemática a todos los pacientes.

- test_monofilamento (Numérico discreto): Número de puntos del pie, sobre un total de 10, en los que el paciente percibe la presión del monofilamento de Semmes-Weinstein (de 0 a 10). Puntuaciones bajas indican pérdida de sensibilidad protectora.

- tabaquismo (Nominal): Hábito tabáquico del paciente. Valores esperados: 'Nunca', 'Exfumador', 'Fumador'.

- consumo_alcohol_semanal (Numérico): Unidades de bebida estándar de alcohol consumidas a la semana, según lo declarado por el paciente.

- actividad_fisica_semanal (Numérico): Minutos semanales de actividad física moderada o intensa declarados por el paciente.

- horas_sueno_diarias (Numérico): Promedio de horas de sueño nocturno declaradas por día.

- adherencia_tratamiento (Ordinal): Grado de cumplimiento terapéutico valorado por el personal de enfermería mediante cuestionario estandarizado. Valores posibles: 'Baja', 'Media', 'Alta'.

- tratamiento_insulina (Booleano): Indica si el paciente recibe insulina, sola o combinada con otros fármacos (1: Sí, 0: No).

- tratamiento_metformina (Booleano): Indica si el paciente recibe metformina (1: Sí, 0: No).

- tratamiento_estatinas (Booleano): Indica si el paciente recibe tratamiento hipolipemiante con estatinas (1: Sí, 0: No).

OBJETIVO: Las cinco variables de salida son binarias (1: complicación presente, 0: complicación ausente) y se predicen de forma simultánea para cada paciente:

- retinopatia (Etiqueta binaria): Retinopatía diabética de cualquier grado, diagnosticada mediante retinografía o exploración de fondo de ojo.

- nefropatia (Etiqueta binaria): Enfermedad renal diabética, diagnosticada por albuminuria persistente y/o descenso mantenido del filtrado glomerular.


Curso 26-27

- neuropatia_periferica (Etiqueta binaria): Polineuropatía diabética periférica, diagnosticada mediante exploración neurológica de los miembros inferiores y/o estudio electromiográfico.

- enfermedad_cardiovascular (Etiqueta binaria): Enfermedad cardiovascular aterosclerótica establecida: cardiopatía isquémica, ictus isquémico o enfermedad arterial periférica.

- higado_graso (Etiqueta binaria): Enfermedad hepática esteatósica asociada a disfunción metabólica (hígado graso), diagnosticada mediante ecografía abdominal.

## 3. TAREAS Y REQUISITOS OBLIGATORIOS

El trabajo debe cubrir rigurosamente las fases del proyecto. El equipo requerirá la resolución detallada de los siguientes apartados:

## 3.1. Análisis Exploratorio de Datos e Identificación de Problemáticas

El alumnado deberá realizar un análisis exploratorio exhaustivo del conjunto de datos para auditar su calidad e identificar todas las limitaciones o problemáticas presentes en las variables. Se requiere obligatoriamente:

- Análisis explícito e identificación de las problemáticas presentes en el dataset.

- Propuesta y aplicación de como mínimo dos soluciones o técnicas de preprocesamiento diseñadas específicamente para mitigar y resolver la/s problemática/s detectada/s. Se deben indicar la/s problemática/s detectada/s y explicar la metodología que se seguirá.

## 3.2. Diseño, Entrenamiento de Modelos, Estrategia de Evaluación y Métricas de Rendimiento

Se exige el entrenamiento y ajuste comparativo de un panel de como mínimo 2 algoritmos de clasificación multi etiqueta.

Para garantizar la validez científica y evitar el sobreajuste (overfitting), el alumnado deberá establecer un esquema de validación sólido, capaz de evaluar todas las combinaciones posibles entre los modelos de entrenamiento y las técnicas de preprocesamiento, a fin de abordar las diferentes problemáticas encontradas. Así se requiere:

- Esquemas de Validación: Establecer un esquema riguroso, justificar la partición de los datos utilizada y analizar los resultados.

- Métricas de Evaluación (Mínimo 3 métricas): Evaluar los modelos utilizando al menos 3 métricas de rendimiento considerando la problemática. Se debe razonar, analítica y clínicamente, qué métrica es la más crítica para la toma de decisiones sanitarias y justificar por qué.

- Ajuste de hiperparámetros: Todos los modelos deben incluir un ajuste de hiperparámetros que justifique su elección.


## 3.4. Conclusiones

Se deberán obtener conclusiones claras, justificadas y razonadas sobre el mejor modelo de predicción. Este análisis podrá realizarse desde diferentes puntos de vista, siempre y cuando todos estén justificados en relación con el problema planteado. En estas conclusiones, sería interesante realizar una valoración tanto cualitativa como cuantitativa de los mejores modelos seleccionados, analizando aspectos como la complejidad, la interpretabilidad y/o la robustez.

## PARTE 3 OPCIONAL

## Test estadísticos

Este apartado es opcional y se valorará positivamente. Se trata de un trabajo de investigación para comparar estadísticamente, una vez obtenidos todos los modelos, cuál es el mejor modelo centrado en una de las métricas. Para ello, se podría realizar una valoración estadística tanto entre pares de modelos. Estos test se podrán aplicar sólo en la parte 1, en la parte 2 o en ambas.
