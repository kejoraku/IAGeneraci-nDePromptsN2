---Sistema de Catastro Inteligente (SCI) ---
Proyecto Final - Entrega N2: Fast Prompting en Acción
Curso: Inteligencia Artificial: Generación de Prompts  
Autor: Raniero De Giusto  
Comisión: N°95970 
Nombre del Archivo: Preentrega2-RanieroDeGiusto.ipynb


1. Introducción

Sistema de Catastro Inteligente (SCI) - Módulo de Fast Prompting para Evaluación Automatizada de Parcelas

---Presentación del Problema a Abordar---
La gestión de datos catastrales, parcelas y solicitudes de visado técnico en los municipios suele ser un proceso sumamente lento, fragmentado y burocrático. Los técnicos municipales y agrimensores pierden jornadas completas analizando normativas legales complejas, códigos de ordenamiento urbano y ordenanzas de edificación para determinar si un proyecto particular cumple con la ley. 

¿Por qué es una problemática?
*   Análisis técnico-legal lento: La lectura y cotejo manual de regulaciones urbanas frente a una solicitud particular toma días por cada expediente ingresado.
*   Falta de visualización ágil: Las imágenes satelitales crudas o los planos técnicos en dos dimensiones no permiten proyectar de forma rápida el impacto visual o espacial de la obra solicitada a futuro.
*   Brecha de comunicación con el ciudadano: Los dictámenes técnicos finales se redactan en un lenguaje legal y de agrimensura que resulta incomprensible para el ciudadano común, lo que genera constantes reclamos, demoras y consultas presenciales duplicadas.

Relevancia de la solución:
Optimizar este proceso mediante Inteligencia Artificial permite reducir drásticamente los tiempos administrativos de resolución. Al automatizar la primera fase de análisis normativo y traducir los datos a un lenguaje claro y a representaciones visuales esquemáticas, los municipios ganan eficiencia, se minimizan los costos operativos y se facilita la toma de decisiones tanto para los funcionarios como para los contribuyentes.

---Desarrollo de la Propuesta de Solución---
El SCI se vincula directamente al desarrollo de modelos de IA generativa mediante el uso estratégico de Prompt Engineering, específicamente aplicando técnicas avanzadas de **Fast Prompting**. El sistema toma los datos de entrada de una parcela y un marco regulatorio de referencia, procesándolos mediante dos flujos optimizados en una única consulta para maximizar la eficiencia y reducir costos de API:

1.  Modelo Texto-Texto (LLM - gpt-4o-mini): Procesa los datos y genera un reporte urbanístico estructurado en tres bloques (Resumen legible para el ciudadano, Restricciones técnicas detectadas y un Prompt visual detallado en inglés).
2.  Modelo Texto-Imagen (Modelo de Difusión - Nightcafe/Stable Diffusion): Utiliza la instrucción visual generada automáticamente por el primer modelo para renderizar un mapa esquemático conceptual o proyección aérea de la parcela bajo análisis.

[Interfaz de Entrada de Datos]
│
└──► Prompt Unificado (System + User con Delimitadores)
│
└──► [OpenAI API - gpt-4o-mini]
│
├──► Reporte Legal y Técnico Simplificado (Salida estructurada)
└──► Instrucción Visual (Prompt en inglés) ──► [Nightcafe / DALL-E] ─► Render Conceptual

---Justificación de la Viabilidad del Proyecto (Análisis de Costos y Riesgos)---
El proyecto es altamente viable desde el punto de vista tecnológico y económico porque implementa una arquitectura basada en **Fast Prompting Unificado**, lo que significa que el sistema realiza **una sola consulta a la API de texto** para obtener tanto el reporte legal como las instrucciones de imagen. Esto elimina la redundancia de llamadas y optimiza el consumo de tokens.

*   Viabilidad Económica (Análisis de Costos): Se selecciona el modelo `gpt-4o-mini` debido a su bajísimo costo operativo ($0.15 por millón de tokens de entrada / $0.60 por millón de tokens de salida). Una consulta estándar del SCI consume aproximadamente 1,200 tokens entre entrada y salida, lo que equivale a un costo aproximado de **$0.00028 USD por expediente procesado**, haciendo la solución sumamente rentable para cualquier municipio. Las pruebas de imagen se realizan en el nivel gratuito de Nightcafe.
*   Análisis de Riesgos de Implementación y Mitigación: 
    *   Riesgo 1: Alucinaciones en Normas Legales. Los modelos de lenguaje genéricos tienden a inventar ordenanzas o confundir indicadores urbanísticos (como el FOS o el FOT) si responden desde su memoria base.
    *   Mitigación (Inyección de Contexto / Grounding): El prompt está diseñado bajo una estructura estricta donde se le inyecta textualmente el fragmento del Código de Ordenamiento Urbano y las leyes de vivienda aplicables. Al modelo se le prohíbe explícitamente usar conocimientos externos al texto provisto.
    *   Riesgo 2: Interpretación legal errónea. Confundir un criterio técnico que derive en una aprobación ilegal.
    *   Mitigación (Validación Humana Mandatoria): El sistema está planteado como un asistente de triaje rápido (POC). El reporte final incluye siempre una advertencia explícita de que el documento no es vinculante y requiere una firma e inspección humana obligatoria antes de su aprobación definitiva.


2. Objetivos
*   Demostrar la factibilidad técnica de una Prueba de Concepto (POC) en una Jupyter Notebook para la evaluación automatizada de expedientes catastrales.
*   Implementar técnicas de Fast Prompting para unificar la generación de reportes escritos y directivas visuales en una sola interacción con el LLM, reduciendo costos operativos.
*   Establecer un entorno de experimentación controlado utilizando un caso de estudio simulado de alta precisión para evaluar las métricas de exactitud de la IA frente a un dictamen de control (Benchmark).


3. Metodología
Para el desarrollo de la POC y el cumplimiento de los objetivos, se implementará el siguiente procedimiento secuencial:
1.  Definición del Caso de Estudio Controlado (Caso Testigo): Se diseña un escenario de simulación basado en un lote urbano típico de media densidad (Lote de 12x30 metros) con una solicitud de edificación comercial y residencial mixta.
2.  Anclaje Legal (Grounding de Datos): Se recopilan y estructuran de fuentes oficiales del Catastro General y Códigos de Edificación vigentes los artículos específicos de la norma (FOS de 0.60, FOT de 1.5, altura máxima de 9 metros y retiro obligatorio).
3.  Procesamiento mediante Fast Prompting: Se ejecuta la consulta a través de un script en Python que recopila las variables interactivamente y las envía de forma limpia al modelo masificando el uso de delimitadores.
4.  Benchmarking y Validación: Se contrastan las respuestas arrojadas por la IA contra un dictamen técnico humano predefinido para medir el porcentaje de precisión en la detección de infracciones del proyecto.


4. Herramientas y Tecnologías
*   Python y Jupyter Notebooks: Entorno principal para programar y demostrar la POC interactiva.
*   OpenAI Python SDK (gpt-4o-mini): Motor de procesamiento de texto seleccionado por su velocidad, bajo costo y precisión en tareas con restricciones de formato.
*   Técnicas de Fast Prompting Aplicadas:
    *   System Role Prompting: Se define un perfil experto estricto ("Agrimensor y asesor legal experto en desarrollo urbano") para forzar un tono formal y preciso.
    *   Delimitadores Estructurados: Uso de etiquetas claras como `[DATOS DE LA PARCELA]` y `[FORMATO DE SALIDA REQUERIDO]` para que el modelo identifique instantáneamente el contexto sin confundir las variables con las instrucciones.
    *   Formateo Estricto de Salida: Se le exige a la IA estructurar su respuesta en bloques numerados específicos, facilitando que el software pueda segmentar el reporte de texto del prompt de imagen automáticamente.
*   Nightcafe AI / Stable Diffusion: Plataforma externa utilizada para ingresar de forma manual el prompt visual generado por la IA en inglés, permitiendo validar la utilidad estética de las proyecciones conceptuales de parcelas.


5. Validación del Modelo Texto-Imagen (Nightcafe)
Para validar la utilidad práctica de la directiva visual generada por nuestra Jupyter Notebook, ingresamos el prompt resultante en la plataforma Nightcafe

El modelo interpretó correctamente las restricciones espaciales de la parcela simulada (12x30 metros) y generó la siguiente vista conceptual esquemática para el catastro municipal:

![Vista Conceptual de la Parcela](./resultado_parcela.jpg)

Nota: Esta imagen funciona como un render conceptual rápido para que el inspector técnico visualice las líneas de retiro antes de acudir al terreno