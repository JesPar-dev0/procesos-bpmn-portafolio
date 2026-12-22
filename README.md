# Modelado de procesos con BPMN

Dos casos de análisis y mejora de procesos: una clínica veterinaria, donde simulé la atención de emergencias y luego la automatizamos, y una distribuidora, donde rediseñamos la toma de pedidos.

Proyectos universitarios en equipo (PUCP, 2026). Herramientas: BPMN 2.0, Bizagi, Kissflow y draw.io.

## Clínica veterinaria Healthy Pets

**El problema.** En una emergencia los resultados de los exámenes quedaban en papel y nadie registraba las horas, así que no había forma de saber cuánto tardaba la atención.

**Mi parte.** Hice el mapa de procesos, el diagrama del tratamiento ambulatorio y el modelo BPMN de emergencias. Después simulé en Bizagi el subproceso "Realizar exámenes de urgencia".

![BPD del subproceso Realizar exámenes de urgencia](healthy-pets/automatizacion-kissflow/BPD_Realizar_examenes_urgencia.png)

**Resultado.**

- En la simulación de 30 días un caso tarda 47 minutos en promedio, y un solo médico alcanza para el volumen de emergencias.
- Automatizamos el subproceso en Kissflow, con ramas paralelas para análisis de sangre y ecografía. En 15 ejecuciones de prueba el promedio fue 46,3 minutos, casi igual a lo simulado, y el 87 % de los casos se atendió en menos de una hora.
- Los exámenes combinados eran los más lentos (59 minutos), así que propusimos que el asistente prepare a la mascota mientras el médico toma la muestra.

<img src="healthy-pets/automatizacion-kissflow/capturas/04_flujo_trabajo.png" alt="Flujo de trabajo en Kissflow con ramas paralelas" width="360">

<details>
<summary>Qué hicimos en el proyecto completo</summary>

1. **Organización y mapa de procesos.** Organigrama y mapa con procesos estratégicos, operativos y de soporte. Se eligió el macroproceso de atención quirúrgica, que es la mayor fuente de ingresos.
2. **Análisis de 4 procesos del área médica**, con ficha de caracterización, narrativa, tabla de actividades y diagrama:
   - PR-02 Atención quirúrgica y programación de cirugías
   - PR-03 Tratamiento ambulatorio y control de inyectables
   - PR-04 Diagnóstico por imágenes (ecografía) y análisis clínicos
   - PR-05 Gestión de emergencias y urgencias médicas
3. **Brechas y mejoras** (ver tabla).
4. **Simulación en Bizagi** del subproceso "Realizar exámenes de urgencia".
5. **Indicadores** de seguimiento mensual para los 4 procesos.

</details>

<details>
<summary>Brechas y mejoras propuestas</summary>

| Proceso | Brecha | Mejora |
|---|---|---|
| Cirugías | El tipo de anestesia se define después de que el responsable firma y paga el 100 %; si hace falta anestesia inhalatoria hay otra fecha y otro cobro. | Evaluar la anestesia en la consulta y emitir un solo presupuesto. |
| Cirugías | La autorización quirúrgica existe solo en papel. | Consentimiento digital y checklist antes de entrar a quirófano. |
| Cirugías | No hay formato para registrar signos vitales y medicamentos durante la cirugía y la recuperación. | Hoja de registro anestésico y de recuperación. |
| Cirugías | En emergencias se exige cobro y firma antes de operar. | Protocolo Fast-Track: el paciente entra de inmediato y recepción regulariza firma y cobro en paralelo. |
| Inyectables | La historia clínica se busca en tarjetas, Excel y fólderes; la espera es de 15 a 40 min. | Historia clínica electrónica. |
| Inyectables | Los recordatorios dependen de una llamada manual. | Recordatorios automáticos por WhatsApp Business. |
| Inyectables | Se compra solo cuando ya falta un inyectable. | Inventario con stock mínimo y alertas. |

</details>

<details>
<summary>Simulación en Bizagi</summary>

Escenario de 30 días con unas 3 emergencias por turno de 12 h (llegadas exponenciales, media de 240 min) y tiempos triangulares por actividad. Se recorrieron los 4 niveles de Bizagi y se compararon dos escenarios.

| Indicador | 2 médicos | 1 médico |
|---|---|---|
| Tiempo promedio sin calendario | 45,6 min | 51,7 min |
| Tiempo promedio con turno de 08:00 a 20:00 | 456,6 min | 535,4 min |
| Utilización del médico (con turno) | 10,2 % | 20,3 % |

- Un caso tarda en promedio 47 min (entre 34 y 63). La ecografía es la actividad más larga (22 min).
- Con un solo médico la utilización se duplica y aparecen esperas, pero el tiempo sube poco: un médico alcanza para este volumen de emergencias.
- El gran salto con calendario se debe a que las emergencias que llegan fuera del turno esperan a que empiece el siguiente.

</details>

<details>
<summary>Indicadores propuestos</summary>

- Cirugías reprogramadas o con cobro adicional por anestesia: máximo 5 %.
- Pacientes que completan los inyectables y asisten al control: mínimo 90 %.
- Tiempo de entrega de resultados de exámenes de rutina: máximo 60 min.
- Tiempo hasta iniciar la atención de una emergencia: máximo 5 min.

</details>

<details>
<summary>Automatización en Kissflow</summary>

**Contexto.** Tomamos el subproceso "Realizar exámenes de urgencia" (parte del PR-05 Gestión de Emergencias). En una emergencia el médico decide desde el inicio si el paciente necesita análisis de sangre, ecografía o ambos, y cuando se piden los dos se hacen en paralelo. Antes los resultados quedaban en papel y no se registraban las horas, así que no había forma de medir cuánto se demoraba.

**Qué hicimos.**

- Modelamos el subproceso en BPD con dos carriles (médico veterinario y asistente) y una compuerta para las ramas de análisis y ecografía.
- Lo automatizamos en Kissflow con 2 datasets (pacientes y catálogo de exámenes), 6 listas, un formulario de 7 secciones y dos ramas paralelas condicionales.
- Definimos dos informes de control: tiempo promedio de atención por nivel de urgencia (meta: 60 minutos o menos y al menos 85 % de casos dentro de la meta) y resultados por nivel de hallazgo y derivación.

**Resultados con 15 ejecuciones de prueba.** El tiempo promedio fue 46,3 minutos (la simulación en Bizagi daba 47). El 87 % de los casos se atendió en 60 minutos o menos. Los exámenes combinados fueron los más lentos (59 minutos en promedio) y por eso propusimos que el asistente prepare a la mascota mientras el médico toma la muestra.

Archivos:

- [BPD del subproceso](healthy-pets/automatizacion-kissflow/BPD_Realizar_examenes_urgencia.png)
- [Catálogo de exámenes](healthy-pets/automatizacion-kissflow/capturas/02_dataset_examenes.png)
- [Formulario](healthy-pets/automatizacion-kissflow/capturas/03_formulario.jpg)
- [Flujo de trabajo con ramas paralelas](healthy-pets/automatizacion-kissflow/capturas/04_flujo_trabajo.png)
- [Permisos por paso](healthy-pets/automatizacion-kissflow/capturas/05_permisos.jpg)
- [Informe 1: tiempo promedio por nivel de urgencia](healthy-pets/automatizacion-kissflow/capturas/10_informe1.jpg)
- [Informe 2: resultados por derivación](healthy-pets/automatizacion-kissflow/capturas/11_informe2.jpg)

Las capturas con datos de pacientes y propietarios no están en el repositorio.

</details>

## Distribuidora Innovación: gestión de pedidos

**El problema.** El 8 % de los pedidos salía con errores porque se registraban a mano y antes de confirmar el stock, que además podía estar atrasado 30 minutos.

**La propuesta.** Un solo canal de pedidos con formulario, revisar el stock con el cliente antes de registrar y validaciones automáticas de precio y cantidad. Optamos por mejoras graduales (Kaizen) porque el 92 % de los pedidos ya salía bien.

Modelo TO-BE (propuesto):

![Modelo TO-BE](distribuidora-innovacion/to-be.png)

<details>
<summary>Detalle del caso: AS-IS, brechas y propuestas</summary>

**Contexto.** Caso de estudio en equipo de 4. Distribuidora Innovación es una distribuidora que recibe más de 500 pedidos diarios de unos 2 000 clientes, sobre todo bodegas, minimarkets y restaurantes. El proceso analizado es la gestión de pedidos. Lo lleva el Departamento de Ventas y el dueño del proceso es el Jefe de Ventas.

**Cómo funciona hoy (AS-IS).** Los pedidos llegan por WhatsApp, teléfono, correo y en persona. El vendedor consulta el stock en un sistema que puede tener hasta 30 minutos de desfase y registra el pedido a mano. Si después aparece un error, tiene que llamar al cliente para corregirlo.

**Brechas.**

- El 8 % de los pedidos sale con algún error: cantidad, precio, producto o disponibilidad.
- El orden de los pasos no ayuda: el pedido se registra antes de confirmar que hay stock.
- Cada canal trae el pedido en un formato distinto y no hay un estándar.
- El inventario que ve el vendedor puede estar atrasado hasta 30 minutos.
- Cada error obliga al vendedor a volver a contactar al cliente, lo que es retrabajo puro.

**Propuestas (TO-BE).**

| Brecha | Propuesta |
|---|---|
| Se registra antes de validar disponibilidad | Reordenar el flujo: recibir el pedido por un solo canal, capturarlo con una plantilla estándar, revisar la disponibilidad con el cliente en línea, registrarlo con validaciones, enviarle un resumen, confirmar y reservar el stock |
| Registro manual propenso a errores | Formulario de pedido en lugar del registro a mano, con control de calidad y un Pareto mensual de los errores |
| Inventario desfasado hasta 30 minutos | Inventario en tiempo real desde una sola base de datos que descuenta el stock al registrar el pedido |
| Muchos canales sin estándar | Un canal oficial (formulario web) y los demás solo como canales de asistencia |
| Precios, cantidades o productos inválidos | Validaciones automáticas que bloquean precios o cantidades incorrectos y productos agotados |

**Por qué Kaizen y no reingeniería.** El 92 % de los pedidos ya sale sin correcciones y las causas de los errores son puntuales y conocidas. Las mejoras piden poca inversión, no detienen la operación y se pueden hacer con los propios vendedores, así que tenía más sentido mejorar por pasos que rediseñar todo el proceso.

Modelo AS-IS (cómo funciona hoy):

![Modelo AS-IS](distribuidora-innovacion/as-is.png)

Archivo editable: [gestion-pedidos-as-is-to-be.drawio](distribuidora-innovacion/gestion-pedidos-as-is-to-be.drawio), con dos páginas: AS-IS y TO-BE. Se abre en [app.diagrams.net](https://app.diagrams.net) o en draw.io de escritorio.

</details>

## Otros diagramas

Otros procesos modelados en BPD:

- [Fiscalización de EPS (SUNASS)](otros-bpd/BPD_Fiscalizacion_EPS_SUNASS.png): proceso de la Dirección de Fiscalización y Sanción, con modalidad en sede o en campo, plazos, recordatorios e inicio de procedimiento sancionador.
- [Distribución de periódicos (La Prensa)](otros-bpd/BPD_Distribucion_La_Prensa.svg): desde el análisis de ventas históricas y la pauta por sector hasta el despacho a transportistas y distribuidores.
