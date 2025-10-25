Este repositorio documenta las etapas iniciales de un proyecto de Análisis de Disparidad Geográfica y Demográfica en el sistema de Donación y Trasplante de Órganos y Tejidos en Argentina.

La Fase 1 se centró en la definición precisa de los objetivos de negocio y la adquisición de datos crudos y oficiales para el análisis.

Definición del Alcance 
Para guiar todo el análisis, se definieron las siguientes preguntas clave, que se intentarán responder con la data obtenida:
Brecha de Demanda: ¿Cómo se relacionan la prevalencia de enfermedad renal por habitante y el volumen total de pacientes en lista de espera a nivel provincial?
Eficiencia Geográfica: ¿Existen provincias con una alta carga de enfermedad (prevalencia) que requieran atención urgente en programas de prevención y donación?
Composición Demográfica: ¿Qué sexo y grupo etario dominan la lista de espera de trasplantes, indicando posibles disparidades en la salud pública?


La calidad de un análisis depende de la fuente de datos. Para este proyecto, se utilizaron fuentes oficiales del Gobierno Argentino.
Fuente Primaria:
INCUCAI (Sistema SINTRA): Reportes públicos sobre Lista de Espera por Jurisdicción y Tasas de Prevalencia de pacientes en diálisis (demanda potencial de trasplante renal).
Desafío y Solución Inicial :
Los datos fueron obtenidos inicialmente como reportes en formatos .xls inestables, lo que provocó errores de lectura en Python (XLRDError).
Solución: Se realizó una limpieza manual inicial de los encabezados fuera de Python y se guardaron los archivos en formato CSV (Delimitado por Comas). Esto resolvió los problemas de compatibilidad y permitió la carga exitosa de los datos en Pandas.
