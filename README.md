# Simulación de un sistema de pago de parqueadero – S30 Módulo 4

## 📌 Descripción del proyecto

Este proyecto desarrolla una simulación de eventos discretos de un sistema de pago de parqueadero de un supercentro comercial, como parte de la **Actividad Didáctica 2 del Módulo 4 (S30)**.

El sistema cuenta con tres cajeros independientes, donde los usuarios llegan para realizar el pago de su servicio de parqueadero. Cada usuario es asignado a una fila y debe esperar su turno, sin posibilidad de cambiar de fila o abandonar el sistema.

El propósito de la simulación es analizar el comportamiento de las filas, los tiempos de espera, los tiempos de servicio y el tiempo total que los usuarios permanecen en el sistema, con el fin de evaluar alternativas de mejora en la atención.

---

## 🎯 Objetivos

- Modelar el comportamiento de un sistema de pago de parqueadero.
- Simular la llegada y atención de diferentes tipos de usuarios.
- Analizar los tiempos de espera, servicio y permanencia en el sistema.
- Comparar el desempeño de los tres cajeros.
- Evaluar diferentes escenarios de asignación de usuarios.
- Proponer estrategias para mejorar la eficiencia del servicio.
- Aplicar procesos de verificación, calibración y validación del modelo de simulación.

---

## ⚙️ Características del modelo

El sistema está compuesto por **tres cajeros independientes**, cada uno con su propia fila de espera.

Los usuarios se clasifican en cuatro tipos según su velocidad de atención:

| Tipo de usuario | Tiempo promedio de servicio | Tiempo promedio entre llegadas | Probabilidad |
|---|---:|---:|---:|
| Rápido | 1 minuto | 3 minutos | 25 % |
| Normal | 3 minutos | 3 minutos | 20 % |
| Lento | 4 minutos | 5 minutos | 27,5 % |
| Muy lento | 6 minutos | 7 minutos | 27,5 % |

### Supuestos del modelo

- Existen tres cajeros independientes.
- Cada cajero atiende una fila diferente.
- Los usuarios no cambian de fila.
- Los usuarios no abandonan el sistema.
- El tiempo de llegada y el tiempo de servicio se modelan mediante distribuciones probabilísticas.
- Los usuarios se asignan a las filas según la estrategia evaluada.
- Se registran los tiempos de llegada, inicio del servicio, finalización del servicio y espera.

---

## 🛠️ Tecnologías utilizadas

- **Python:** lenguaje de programación utilizado para desarrollar la simulación.
- **Google Colab:** entorno de ejecución y desarrollo del notebook.
- **NumPy:** generación de valores aleatorios y cálculos estadísticos.
- **Pandas:** organización y análisis de los resultados.
- **Matplotlib:** elaboración de gráficas para visualizar el comportamiento de la simulación.
- **Simulación de eventos discretos:** metodología utilizada para representar el funcionamiento del sistema.

---

## 📊 Metodología

El desarrollo del proyecto se realizó en las siguientes etapas:

1. **Definición del problema:** identificación de las características del sistema de pago y sus restricciones.
2. **Construcción del modelo:** definición de los tipos de usuarios, parámetros de llegada y servicio, y funcionamiento de los cajeros.
3. **Implementación:** desarrollo de la simulación utilizando Python en Google Colab.
4. **Ejecución de experimentos:** realización de 100 réplicas para analizar el comportamiento del sistema.
5. **Análisis estadístico:** cálculo de promedios, desviaciones estándar, intervalos de confianza y errores relativos.
6. **Comparación de escenarios:** evaluación de diferentes estrategias de asignación de usuarios.
7. **Verificación y validación:** revisión del funcionamiento del código y comparación con resultados teóricos de referencia.
8. **Análisis del estado transitorio:** evaluación de la posible eliminación del período inicial de la simulación.

---

## 📈 Resultados principales

Se realizaron **100 réplicas de la simulación** para analizar los indicadores generales del sistema.

| Indicador | Resultado promedio |
|---|---:|
| Tiempo promedio de espera | 1,7753 minutos |
| Tiempo promedio en el sistema | 5,3742 minutos |
| Tiempo promedio de servicio | 3,5990 minutos |
| Error relativo del tiempo de espera | 10,11 % |
| Error relativo del tiempo en el sistema | 4,94 % |
| Error relativo del tiempo de servicio | 2,91 % |

El error relativo del tiempo promedio de espera fue del 10,11 %, por encima del objetivo del 5 %. Por lo tanto, los resultados presentan variabilidad estadística y deben interpretarse teniendo en cuenta esta limitación.

### Comparación entre cajeros

| Cajero | Clientes atendidos | Servicio promedio (min) | Espera promedio (min) | Tiempo en sistema (min) |
|---|---:|---:|---:|---:|
| Cajero 1 | 5.611 | 3,587 | 1,575 | 5,162 |
| Cajero 2 | 5.581 | 3,637 | 1,823 | 5,460 |
| Cajero 3 | 5.611 | 3,585 | 1,849 | 5,433 |

El cajero 3 presentó el menor tiempo promedio de servicio, mientras que el cajero 2 presentó el mayor. Sin embargo, las diferencias son pequeñas, por lo que no se puede concluir que un cajero sea significativamente más rápido que otro.

### Análisis por tipo de usuario

| Tipo de usuario | Usuarios | Servicio promedio (min) | Espera promedio (min) | Tiempo en sistema (min) |
|---|---:|---:|---:|---:|
| Rápido | 4.188 | 1,012 | 2,014 | 3,026 |
| Normal | 3.412 | 2,869 | 2,061 | 4,930 |
| Lento | 4.586 | 4,036 | 1,617 | 5,652 |
| Muy lento | 4.617 | 6,064 | 1,409 | 7,473 |

Los resultados muestran que los usuarios muy lentos presentan el mayor tiempo de servicio y permanencia en el sistema. Por su parte, los usuarios rápidos presentan el menor tiempo de servicio.

---

## 🔄 Comparación de escenarios

Se evaluaron diferentes alternativas de funcionamiento para identificar posibles mejoras en la atención.

| Escenario | Cajeros | Espera promedio (min) | Percentil 95 de espera (min) | Tiempo promedio en sistema (min) |
|---|---:|---:|---:|---:|
| Asignación aleatoria | 3 | 1,632 | 9,725 | 5,169 |
| Asignación aleatoria | 4 | 1,290 | 8,383 | 4,960 |
| Asignación por menor carga | 3 | 0,073 | 0,207 | 3,573 |

### Criterios de decisión

Para comparar los escenarios se establecieron los siguientes criterios:

- Tiempo promedio de espera inferior a 3 minutos.
- Percentil 95 del tiempo de espera inferior a 5 minutos.

El escenario de **tres cajeros con asignación al cajero de menor carga** presentó los mejores resultados, cumpliendo ambos criterios establecidos.

Esto sugiere que una estrategia de distribución más equilibrada de los usuarios podría mejorar el desempeño del sistema sin necesidad de aumentar la cantidad de cajeros.

---

## ✅ Verificación, calibración y validación

### Verificación

Se realizaron comprobaciones básicas sobre el funcionamiento de la simulación, verificando que:

- Los tiempos de espera no fueran negativos.
- El inicio del servicio no ocurriera antes de la llegada del usuario.
- Los tiempos de servicio fueran consistentes.
- Los registros generados correspondieran con el comportamiento esperado del modelo.

### Calibración

Los parámetros utilizados en el modelo fueron establecidos a partir de los valores definidos en el planteamiento de la actividad, incluyendo los tiempos de llegada, tiempos de servicio y probabilidades de cada tipo de usuario.

### Validación

Se realizó una comparación con un caso de referencia teórico de una cola M/M/1 para un usuario rápido.

| Indicador | Resultado teórico | Resultado simulado |
|---|---:|---:|
| Tiempo promedio en el sistema | 1,5000 min | 1,5103 min |
| Tiempo promedio de espera | 0,5000 min | 0,5018 min |

La cercanía entre los valores teóricos y simulados permitió comprobar el comportamiento del modelo en este caso de referencia.

---

## ⏳ Análisis del estado transitorio

Se evaluó la eliminación del estado transitorio mediante un procedimiento exploratorio.

| Indicador | Antes | Después |
|---|---:|---:|
| Observaciones | 204 | 204 |
| Tiempo promedio de espera | 2,3500 min | 2,3500 min |
| Observaciones eliminadas | — | 0 |

En la ejecución realizada, el punto de corte fue de cero observaciones. Por lo tanto, no se eliminaron datos y los promedios antes y después permanecieron iguales.

Este resultado constituye una limitación del análisis, ya que no se logró evidenciar una eliminación efectiva del período transitorio.

---

## 💡 Propuesta de mejora

Se propone mantener los tres cajeros y evaluar la implementación de una estrategia de asignación de usuarios basada en la menor carga de trabajo.

Esta estrategia busca distribuir de forma más equilibrada las llegadas entre los cajeros, reduciendo los tiempos de espera y evitando que una fila se congestione mientras otra presenta menor demanda.

Los resultados de la simulación sugieren que esta alternativa puede mejorar la atención sin incrementar inicialmente los recursos disponibles.

---

## 📝 Conclusiones

- La simulación permitió representar el funcionamiento de un sistema de pago de parqueadero con tres cajeros independientes.
- Los tiempos de espera y permanencia dependen de las características de los usuarios y de la distribución de las llegadas.
- Las diferencias entre los cajeros fueron pequeñas, por lo que no se evidenció una diferencia significativa en su velocidad de servicio.
- La estrategia de asignación por menor carga presentó mejores resultados que la asignación aleatoria en los escenarios evaluados.
- La comparación con un caso teórico M/M/1 permitió realizar una validación de referencia del modelo.
- El error relativo del tiempo promedio de espera fue superior al objetivo establecido, por lo que se recomienda realizar más experimentos para aumentar la precisión estadística.
- La eliminación del estado transitorio no descartó observaciones en la ejecución presentada, por lo que esta parte debe considerarse una limitación.

---

## 📂 Contenido del repositorio

- `S30_Actividad_2_Simulacion_Parqueadero.ipynb`: notebook de Google Colab con el desarrollo, ejecución y análisis de la simulación.
- `README.md`: documentación general del proyecto.

---

## ▶️ Ejecución del proyecto

El notebook puede ejecutarse desde Google Colab:

1. Descargar o clonar este repositorio.
2. Abrir el archivo `.ipynb` desde Google Colab.
3. Ejecutar las celdas en orden.
4. Revisar las tablas, gráficas y resultados generados.

---

## 👩‍🎓 Contexto académico

**Asignatura:** Simulación

**Actividad:** Actividad Didáctica 2 – Módulo 4

**Programa:** Ingeniería en Desarrollo de Software

**Institución:** IU Digital de Antioquia

---

## 👥 Autores

Dilbani Enriquez B
