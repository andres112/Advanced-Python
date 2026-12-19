# PYAI — Plan de trabajo y seguimiento
## Análisis exploratorio de la siniestralidad vial en Suiza (Swiss Road Safety)

**Asignatura:** Python para la Inteligencia Artificial (01MIAR)  
**Entregable final:** un notebook `.ipynb` reproducible  
**Estado general:** sección 1 completada; sección 2 en curso  
**Inicio del seguimiento:** 13 de diciembre de 2026  
**Fuente principal:** Federal Roads Office (FEDRO/ASTRA) — [Datos oficiales](https://opendata.swiss/en/dataset/strassenverkehrsunfalle-mit-personenschaden)  
**Convocatoria 1:** 18 de enero de 2027, 08:00 CET  
**Convocatoria 2:** 22 de febrero de 2027, 08:00 CET

> **Uso del documento:** marcar `[x]` cuando cada tarea se haya realizado y revisado. Completar la fecha y las observaciones de cada etapa. No se dan por completados los análisis ni se anticipan resultados.

---

## 1. Objetivos y criterios

**Objetivo principal:** analizar los accidentes de tráfico con lesiones personales registrados en Suiza, usando Python y Pandas para obtener estadísticas y visualizaciones que respondan a preguntas de investigación bien definidas.

**Objetivo secundario (opcional):** entrenar un modelo de clasificación sencillo con scikit-learn, siempre que aporte valor a los hallazgos del análisis exploratorio y sea apropiado para el nivel de la asignatura.

### Rúbrica académica

| Área | Peso | Enfoque de seguimiento |
|---|---:|---|
| Datos | 50 % | Análisis preliminar, tratamiento justificado y resultados finales |
| Visualizaciones | 30 % | Claridad, interpretación y relevancia de los gráficos |
| Estilo | 20 % | Redacción, estructura del notebook y referencias |

**Requisitos de entrega:** fichero `.ipynb`; identificar fuentes; describir cantidad/tipos/ausentes; visualización preliminar; objetivos; procedimiento en Python; visualización final; reflexión; celdas Markdown y código intercaladas. Si el conjunto de datos no se descarga desde el notebook, adjuntarlo comprimido. No compartir código ni resultados en foros.

## 2. Preguntas de investigación

| ID | Pregunta | Apartado asignado | Estado |
|---|---|---|---|
| P1 | ¿Cómo ha evolucionado el número y la gravedad de los accidentes en Suiza? | 3.1 | Pendiente |
| P2 | ¿En qué meses, días de la semana y horas se concentran más accidentes? | 3.2 | Pendiente |
| P3 | ¿Qué tipos de accidentes son más frecuentes? | 3.3 | Pendiente |
| P4 | ¿Qué relación existe entre la gravedad, el tipo de vía y los usuarios involucrados? | 3.4 y 4 | Pendiente |
| P5 | ¿Qué cantones concentran más accidentes y cómo se distribuyen geográficamente? | 3.5 | Pendiente |
| P6 | ¿Existen asociaciones estadísticas relevantes entre las características del accidente y su gravedad? | 4 | Pendiente |
| P7 (opcional) | ¿Es posible clasificar la gravedad de un accidente registrado a partir de sus características? | 5 | No aplica (modelo descartado) |

**Periodo de estudio propuesto:** 2011–2025, pendiente de verificar contra los archivos efectivamente descargados.

## 3. Panel general de progreso

| Sección | Estado | Fecha de revisión | Observaciones |
|---|---|---|---|
| 1. Dataset y objetivos | Completada | 2026-12-19 | Motivación, selección del dataset, objetivos y siete preguntas de investigación aprobados. |
| 2. Preparación de los datos | En curso | 2026-12-19 | Inicio de 2.1: obtención y lectura del CSV oficial. |
| 3. Exploración y visualización | Pendiente | — | — |
| 4. Análisis de relaciones | Pendiente | — | — |
| 5. Modelo predictivo (opcional) | Descartado | 2026-12-19 | Fuera del alcance acordado de la asignatura. |
| 6. Conclusiones | Pendiente | — | — |
| 7. Referencias | Pendiente | — | — |
| 8. Declaración de uso de IA | Pendiente | — | — |
| Revisión final y entrega | Pendiente | — | — |

---

## 4. Desarrollo por secciones y comprobaciones

### Sección 1. Dataset escogido y objetivos del estudio

**Finalidad:** contextualizar el problema, justificar la fuente, delimitar el alcance y fijar las preguntas.

- [x] Redactar una breve introducción a la siniestralidad vial en Suiza.
- [x] Identificar al proveedor de datos y registrar el enlace oficial.
- [x] Explicar la naturaleza de los registros (accidentes con daños personales; no todos los incidentes).
- [x] Definir periodo, cobertura y limitaciones iniciales, sujetos a validación.
- [x] Describir el objetivo principal y el secundario opcional. *(Completado según el alcance aprobado: objetivo general y cuatro específicos, sin modelo predictivo.)*
- [x] Incluir explícitamente las preguntas P1–P7 (con P7 marcada como opcional). *(Completado con siete preguntas descriptivas y estadísticas; la antigua P7 predictiva no aplica.)*
- [x] Revisar claridad, ortografía y referencias.

**Criterio de finalización:** el lector entiende el propósito del trabajo, el origen del dataset y las preguntas que se responderán.

### Sección 2. Preparación del dataset

#### 2.1. Obtención y lectura

- [ ] Acceder a la fuente oficial y descargar/obtener los datos.
- [ ] Confirmar formato, licencia, versión, fecha de actualización y ficheros necesarios.
- [ ] Confirmar nombres reales de columnas y definiciones del proveedor.
- [ ] Leer el conjunto de datos en Pandas.
- [ ] Mostrar `head()`, `shape`, `columns` e información básica.
- [ ] Documentar procedimiento de descarga para reproducibilidad.

#### 2.2. Análisis preliminar

- [ ] Identificar tipos de datos mediante `info()`/`dtypes`.
- [ ] Examinar variables numéricas con `describe()` cuando corresponda.
- [ ] Contar nulos con `isna().sum()` y evaluar su significado.
- [ ] Comprobar duplicados e identificadores.
- [ ] Revisar categorías y posibles valores anómalos.
- [ ] Elaborar el **primer gráfico**: evolución del número de accidentes por año.

#### 2.3. Limpieza y transformaciones

- [ ] Convertir fechas y horas al tipo correcto.
- [ ] Tratar datos faltantes y justificar cada decisión.
- [ ] Identificar y resolver duplicados verdaderos, si los hay.
- [ ] Crear variables derivadas: año, mes, día, hora, fin de semana y tramo horario.
- [ ] Verificar el resultado después de la limpieza.
- [ ] Documentar filas eliminadas o transformadas y sus motivos.

**Criterio de finalización:** datos listos para analizar, calidad documentada y notebook ejecutable de principio a fin.

### Sección 3. Exploración y visualización de la información

**Regla común:** para cada pregunta, presentar metodología, código, gráfico e interpretación (sin inventar conclusiones antes de calcular).

#### 3.1. Evolución temporal — P1
- [ ] Calcular accidentes anuales y cambios porcentuales.
- [ ] Distinguir niveles de gravedad publicados.
- [ ] Graficar tendencias de conteos y/o proporciones de gravedad.
- [ ] Interpretar cambios y posibles limitaciones de comparación.

#### 3.2. Patrones temporales — P2
- [ ] Agrupar por mes, día y hora.
- [ ] Crear gráficos de frecuencias temporalmente comparables.
- [ ] Elaborar mapa de calor día de semana × hora.
- [ ] Describir los periodos con mayor concentración y sin atribuir causalidad.

#### 3.3. Tipología de accidentes — P3
- [ ] Agrupar y ordenar tipos de accidente.
- [ ] Calcular porcentajes por categoría.
- [ ] Crear gráfico de barras con etiquetas legibles.
- [ ] Interpretar diferencias y composición de los registros.

#### 3.4. Gravedad y características — P4
- [ ] Cruzar gravedad con tipo de vía.
- [ ] Comparar participación de peatones, bicicletas y motocicletas, si los campos lo permiten.
- [ ] Priorizar proporciones por grupo frente a comparaciones de conteos aislados.
- [ ] Visualizar con barras apiladas normalizadas o mapas de calor.
- [ ] Indicar las limitaciones por diferencias de exposición al tráfico.

#### 3.5. Distribución geográfica — P5
- [ ] Verificar disponibilidad de cantón y/o coordenadas.
- [ ] Calcular conteos por cantón y un ranking.
- [ ] Representar espacialmente con Folium si resulta técnicamente razonable.
- [ ] Evitar comparar conteos cantonales como si fueran tasas de riesgo.
- [ ] Interpretar concentraciones y diferencias regionales.

**Criterio de finalización:** las preguntas P1–P5 cuentan con evidencia visual legible e interpretación contextualizada.

### Sección 4. Relaciones entre variables y análisis estadístico — P6

- [ ] Construir tablas de contingencia entre gravedad y variables categóricas.
- [ ] Calcular frecuencias absolutas y porcentajes por categoría.
- [ ] Representar relaciones mediante mapas de calor o barras normalizadas.
- [ ] Evaluar si procede una prueba chi-cuadrado de independencia.
- [ ] Si se utiliza, comprobar supuestos e interpretar magnitud/limitaciones.
- [ ] Evitar usar Pearson sobre códigos numéricos arbitrarios de categorías.
- [ ] Distinguir asociación estadística de causalidad.

**Criterio de finalización:** la pregunta P6 se responde con medidas apropiadas para el tipo de variable.

### Sección 5. Modelo predictivo (opcional) — P7

**Decisión pendiente:** incluir solamente si mejora el trabajo sin restar calidad a los apartados principales.

- [ ] Verificar que la variable de gravedad permite una clasificación coherente.
- [ ] Definir objetivo binario (p. ej., leve frente a grave/mortal), si es justificable.
- [ ] Escoger variables predictoras disponibles sin fuga de información.
- [ ] Preparar/codificar predictores categóricos.
- [ ] Separar entrenamiento y prueba (preferencia: años anteriores vs. posteriores).
- [ ] Entrenar `DecisionTreeClassifier` de profundidad reducida.
- [ ] Comparar con un modelo ingenuo de referencia.
- [ ] Presentar matriz de confusión y métricas adecuadas a posibles clases desbalanceadas.
- [ ] Visualizar el árbol e interpretar sus reglas.
- [ ] Documentar que es una clasificación descriptiva de accidentes registrados, no una predicción de que ocurrirá un accidente.

**Criterio de inclusión:** datos apropiados, interpretación clara, ausencia de fuga de información y resultados útiles frente a la referencia.

### Sección 6. Conclusiones

- [ ] Responder P1–P6 individualmente y P7 solo si se incluyó el modelo.
- [ ] Seleccionar los hallazgos más importantes y su evidencia.
- [ ] Incluir una visualización final que sintetice el objetivo conseguido.
- [ ] Señalar límites del dataset y del análisis.
- [ ] Escribir un párrafo breve de reflexión sobre lo aprendido.

**Criterio de finalización:** las conclusiones están sustentadas por resultados calculados y no contienen inferencias causales injustificadas.

### Sección 7. Referencias bibliográficas

- [ ] Referenciar el dataset oficial, metadatos, documentación y fecha de consulta.
- [ ] Añadir documentación de Python y librerías cuando se utilice como fuente conceptual.
- [ ] Mantener formato APA consistente.
- [ ] Comprobar que todos los enlaces funcionan y que las referencias citadas aparecen en la lista.

### Sección 8. Declaración del uso de IA

- [ ] Declarar herramientas realmente utilizadas (ChatGPT y Copilot solo si corresponde).
- [ ] Describir búsqueda exploratoria de fuentes y planificación, cuando se haya realizado.
- [ ] Describir apoyo efectivo en redacción, formato y referencias.
- [ ] Declarar sugerencias/revisión de código y su validación con documentación oficial.
- [ ] Declarar generación de imágenes únicamente si se emplean en el trabajo.
- [ ] Verificar correspondencia con la normativa académica.

---

## 5. Revisión final antes de entregar

- [ ] El `.ipynb` se abre y ejecuta sin errores desde una sesión limpia (Kernel → Restart & Run All).
- [ ] Se documentan dependencias y método de obtención de datos.
- [ ] Las rutas utilizadas son reproducibles, sin depender de ubicaciones personales.
- [ ] Los gráficos tienen títulos, etiquetas, unidades y leyendas legibles.
- [ ] Toda figura relevante tiene interpretación y responde una pregunta concreta.
- [ ] Las preguntas iniciales tienen respuesta en conclusiones.
- [ ] Los números y afirmaciones son consistentes con los resultados del notebook.
- [ ] Las referencias y la declaración de IA están completas.
- [ ] Se adjunta dataset comprimido si no puede descargarse desde el notebook.
- [ ] Se verifica el formato final y las restricciones de la plataforma académica.

## 6. Herramientas previstas

- **Pandas:** lectura, inspección, limpieza, agregaciones y análisis.
- **NumPy:** cálculos numéricos cuando sean necesarios.
- **Matplotlib / Seaborn:** visualizaciones estadísticas.
- **Folium (opcional):** mapas geográficos.
- **scikit-learn (opcional):** clasificación sencilla y métricas.
- **JupyterLab:** entorno de desarrollo y entrega.

## 7. Registro de decisiones y avances

Completar una entrada cuando terminemos una sección o cambiemos significativamente el enfoque.

| Fecha | Sección | Decisión / hallazgo | Próximo paso | Aprobación |
|---|---|---|---|---|
| 2026-12-13 | Planificación | Se aprueba la estructura del trabajo y el dataset Swiss Road Safety. | Esperar instrucción para comenzar la sección 1. | Sí |
| 2026-12-19 | Sección 1 | Motivación, selección del dataset, objetivos y siete preguntas de investigación aprobados. Se adopta el término severidad; se descarta el modelo predictivo y se aplaza la decisión sobre el dataset complementario de población. | Comenzar sección 2.1. | Sí |
| — | — | — | — | — |

---

**Estado actual:** sección 1 completada y aprobada. Sección 2.1 en curso. **Todavía no se han cargado ni analizado los datos.**
