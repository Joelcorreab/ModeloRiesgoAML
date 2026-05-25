# Modelo de Riesgo AML — Detección de Anomalías Transaccionales

Este proyecto desarrolla un sistema de detección de comportamientos inusuales en medios de pago digitales orientado a la prevención del lavado de activos. Se trabajó sobre el dataset PaySim, un simulador de transacciones financieras móviles con aproximadamente 6.3 millones de operaciones, combinando métodos estadísticos clásicos con aprendizaje automático no supervisado.

El enfoque central del análisis es el comportamiento de los destinatarios de fondos y no de los originantes, dado que las tipologías de dispersión en lavado de activos suelen converger hacia una única cuenta concentradora. El resultado final es una lista priorizada de clientes en tres niveles de riesgo: Crítico, Alto y Medio.


## ¿De qué trata el proyecto?

Dentro de la gestión de riesgo AML, analizar transacciones de forma aislada no tiene valor. El valor aparece cuando se construye un perfil transaccional del cliente en un período determinado, en este caso mensual, y se evalúa si ese comportamiento es coherente con lo esperado para su segmento. Este proyecto hace exactamente eso: agrupa el comportamiento de cada cliente del Segmento 1 y aplica tres métodos independientes para identificar quién se aleja del patrón normal.


## Dataset

Se utilizó PaySim, un simulador desarrollado con base en datos reales de una empresa de servicios financieros en África, diseñado para investigación en detección de fraude. En este proyecto se reutilizó exclusivamente para análisis AML.

El archivo fuente es PS_20174392719_1491204439457_log.csv con 6.3 millones de registros. Al momento de la ingesta se almacena en una base de datos SQLite local bajo el nombre transacciones_bancarias, lo que permite trabajar con SQL sobre el dataset completo sin necesidad de cargarlo en memoria en cada consulta.

El dataset no está incluido en el repositorio por su tamaño. Puede descargarse desde Kaggle: https://www.kaggle.com/datasets/ealaxi/paysim1


## Segmentación del universo de destinatarios

Un paso crítico antes de cualquier modelado fue determinar que los destinatarios no son una población homogénea. Mezclar clientes, cajeros y comercios en el mismo análisis distorsionaría el comportamiento promedio del ecosistema y elevaría artificialmente la tasa de falsos positivos.

Se identificaron tres segmentos:

Segmento 1 — Personas naturales: 82,986 cuentas con prefijo C que no operan como destino exclusivo de CASH_OUT. Este es el segmento de análisis.

Segmento 2 — CNBs y cajeros: 488,975 cuentas que concentran exclusivamente operaciones de retiro en efectivo. Representan la infraestructura física de la institución y se excluyen del análisis.

Segmento 3 — Merchants y comercios: 2,150,401 cuentas con prefijo M que procesan exclusivamente transacciones de tipo PAYMENT. También se excluyen.


## Análisis de concentración

Antes de aplicar los modelos se construyó una curva de concentración para el Segmento 1. El resultado confirmó que el top 15% de los clientes con mayor actividad concentra el 63.7% del monto total transaccionado. Este efecto de cola larga justifica la priorización del monitoreo sobre ese subconjunto y también señala que un falso positivo en ese grupo supone riesgo legal, reputacional y pérdidas para el negocio.


## Métodos aplicados

Se aplicaron tres métodos de forma completamente independiente, sin que los resultados de uno alimenten a otro.

El método IQR calcula el rango intercuartílico para monto y número de transacciones y establece un límite superior según la fórmula Q3 + 1.5 × IQR. Un cliente es marcado como inusual si supera el límite en al menos una de las dos variables. Los límites obtenidos fueron 858,942.63 para monto y 1 para transacciones. Alertó a 8,074 clientes, el 9.72% del Segmento 1.

El método Z-Score mide cuántas desviaciones estándar se aleja cada cliente de la media del segmento en monto y frecuencia, con umbral Z mayor a 3. Se aplicó condición disyuntiva: basta con que una de las dos variables supere el umbral para generar alerta. Alertó a 901 clientes, el 1.08% del Segmento 1.

El Isolation Forest es un modelo de aprendizaje no supervisado basado en árboles de decisión aleatorios. La intuición es que los puntos anómalos son más fáciles de aislar y requieren menos divisiones del espacio de características que los normales. Se entrenó sobre una matriz de seis features de comportamiento por cliente con un parámetro de contaminación del 1.5%, calibrado según la capacidad operativa disponible para revisión manual. Alertó a 1,245 clientes.

Las seis features del modelo son: MontoTotalRecibido, MontoMaximoRecibido, TotalTrxRecibidas, TrxVaciadoOrigen (transacciones donde la cuenta origen quedó en saldo cero), TrxEnMadrugada (operaciones entre 00:00 y 05:00 AM) y RangoHorasActivo (diferencia entre el step máximo y mínimo del cliente).


## Cruce de alertas y niveles de prioridad

Como paso final se cruzaron las tres listas para identificar qué clientes fueron detectados por más de un método simultáneamente. Cuando métodos con lógicas completamente distintas coinciden en el mismo cliente, la alerta tiene un respaldo técnico significativamente más sólido.

Los resultados del cruce fueron los siguientes:

730 clientes detectados por los tres métodos simultáneamente — nivel Crítico
171 clientes detectados por IQR y Z-Score — nivel Alto
449 clientes detectados por IQR e Isolation Forest — nivel Alto
0 clientes detectados por Z-Score e Isolation Forest sin pasar por IQR
6,724 clientes detectados exclusivamente por IQR — nivel Medio
0 clientes detectados exclusivamente por Z-Score
66 clientes detectados exclusivamente por Isolation Forest — nivel Medio

El hallazgo más relevante es que ningún cliente apareció exclusivamente en Z-Score e Isolation Forest sin haber pasado por IQR, lo que confirma que el IQR captura la totalidad del universo de riesgo real y opera como primera capa de cobertura del sistema.


## Conclusiones

Ninguno de los tres métodos es suficiente por sí solo pero combinados forman un sistema complementario. El IQR garantiza cobertura total. El Z-Score y el Isolation Forest priorizan dentro de ese universo, cada uno desde una lógica distinta: el Z-Score identifica extremos estadísticos puros mientras que el Isolation Forest captura combinaciones de comportamiento multivariado que no son extremas en ninguna variable individual pero resultan inusuales en conjunto.

Los 730 clientes del centro de la intersección son el subconjunto de mayor prioridad para cualquier institución que implemente este sistema.


## Limitaciones

El dataset PaySim es sintético y los patrones aprendidos pueden no generalizar perfectamente a transacciones reales de otros mercados o geografías.

El modelo no tiene acceso a información contextual del cliente como perfil KYC, historial o fuente de fondos, lo que limita su capacidad de discriminar entre actividad legítima e ilícita en casos borderline.

La ausencia de datos etiquetados impide calcular métricas de precisión y recall reales. La evaluación debe incorporar el feedback del equipo de cumplimiento a medida que se revisan casos.


## Recomendaciones para producción

Usar el IQR como capa de elegibilidad y no como generador directo de alertas operativas. Su función óptima es construir el universo de investigación sobre el cual se aplican los otros métodos.

Implementar un sistema de retroalimentación desde el primer mes donde los analistas registren verdaderos y falsos positivos para permitir el reentrenamiento periódico del modelo.

Enriquecer las features del Isolation Forest con datos KYC como edad, provincia de residencia, actividad económica declarada y nivel de ingresos. Esto permitiría al modelo detectar inconsistencias entre lo que el cliente declaró ser y lo que su comportamiento transaccional real refleja, que es el núcleo del análisis AML.

No usar el Isolation Forest como único sustento de un reporte regulatorio. Por su naturaleza de caja negra el modelo no produce una explicación auditable por sí solo. Todo reporte formal debe estar respaldado por las métricas interpretables del Z-Score o del IQR.

Revisar trimestralmente el parámetro de contaminación del Isolation Forest según la tasa de confirmación real de casos para mantener el modelo calibrado a la realidad operativa de la institución.


## Requisitos

pandas, numpy, matplotlib, seaborn, scikit-learn, sqlite3


## Autor

Joel Correa 
