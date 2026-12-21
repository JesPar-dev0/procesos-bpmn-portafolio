# Portafolio de modelado de procesos (BPMN)

Trabajos del curso Modelado y Automatización de Procesos Empresariales (MAPE) de la PUCP, ciclo 2026-2, hechos en el grupo 5 del horario 0782. Incluye análisis de procesos, diagramas BPD en BPMN 2.0 y la automatización de un subproceso en Kissflow.

## Caso 1: Veterinaria Healthy Pets (proyecto integrador)

**Contexto.** Healthy Pets VET E.I.R.L. es una clínica veterinaria de Los Olivos, Lima. Uno de sus objetivos estratégicos es reducir el tiempo de espera en recepción, consultorio y entrega de resultados de laboratorio. Analizamos dos procesos del área médica:

- **PR-02 Atención Quirúrgica y Programación de Cirugías**, elegido por su impacto financiero y porque coordina recepción, área médica, área asistencial y administración.
- **PR-03 Tratamiento Ambulatorio y Control de Inyectables**, el proceso que más se repite en el día a día.

**Brechas encontradas y propuestas.**

| Proceso | Brecha | Propuesta |
|---|---|---|
| PR-02 | El tipo de anestesia se define después de que el responsable firma y paga, lo que obliga a reprogramar y cobrar de nuevo | Evaluar la anestesia en la consulta y emitir un solo presupuesto quirúrgico |
| PR-02 | La autorización quirúrgica existe solo en papel dentro del fólder de la historia clínica | Consentimiento digital y checklist preoperatorio |
| PR-02 | No hay formato para registrar signos vitales y medicamentos durante la cirugía y la recuperación | Hoja de registro anestésico y de recuperación firmada |
| PR-02 | Se exige el cobro y la firma antes del quirófano también en emergencias vitales | Protocolo "Fast-Track": el paciente entra primero y el trámite se hace en paralelo |
| PR-03 | La historia clínica se busca en tarjetas, un Excel y fólderes físicos, con esperas de 15 a 40 minutos | Historia clínica electrónica |
| PR-03 | El recordatorio de controles depende de una llamada manual | Recordatorios automáticos por WhatsApp Business |
| PR-03 | Los inyectables se compran cuando ya faltan, sin punto de reorden | Control de inventario con stock mínimo y alertas |

Mi parte en este avance: el mapa de procesos y el flujograma del proceso 2.

Archivo: [TA_EQ05_proyecto_integrador.pdf](healthy-pets/proyecto-integrador/TA_EQ05_proyecto_integrador.pdf) (avance parcial, 22 páginas).

## Caso 2: Healthy Pets, automatización de exámenes de urgencia en Kissflow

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

## Caso 3: Distribuidora Innovación S.A.C., gestión de pedidos (AS-IS y TO-BE)

**Contexto.** Caso de estudio de la Práctica 3 (equipo de 4). Distribuidora Innovación es una distribuidora que recibe más de 500 pedidos diarios de unos 2 000 clientes, sobre todo bodegas, minimarkets y restaurantes. El proceso analizado es la gestión de pedidos. Lo lleva el Departamento de Ventas y el dueño del proceso es el Jefe de Ventas.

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

Archivo: [gestion-pedidos-as-is-to-be.drawio](distribuidora-innovacion/gestion-pedidos-as-is-to-be.drawio), con dos páginas: AS-IS y TO-BE. Se abre en [app.diagrams.net](https://app.diagrams.net) o en draw.io de escritorio.

## Otros diagramas BPD

Diagramas hechos para las prácticas del curso:

- [Fiscalización de EPS (SUNASS)](otros-bpd/BPD_Fiscalizacion_EPS_SUNASS.png): proceso de la Dirección de Fiscalización y Sanción, con modalidad en sede o en campo, plazos, recordatorios e inicio de procedimiento sancionador.
- [Distribución de periódicos (La Prensa)](otros-bpd/BPD_Distribucion_La_Prensa.svg): desde el análisis de ventas históricas y la pauta por sector hasta el despacho a transportistas y distribuidores.

## Herramientas

BPMN 2.0, draw.io (AS-IS y TO-BE), Bizagi (simulación del subproceso) y Kissflow (automatización low-code).
