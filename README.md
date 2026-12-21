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

## Otros diagramas BPD

Diagramas hechos para las prácticas del curso:

- [Fiscalización de EPS (SUNASS)](otros-bpd/BPD_Fiscalizacion_EPS_SUNASS.png): proceso de la Dirección de Fiscalización y Sanción, con modalidad en sede o en campo, plazos, recordatorios e inicio de procedimiento sancionador.
- [Distribución de periódicos (La Prensa)](otros-bpd/BPD_Distribucion_La_Prensa.svg): desde el análisis de ventas históricas y la pauta por sector hasta el despacho a transportistas y distribuidores.

## Herramientas

BPMN 2.0, Bizagi (simulación del subproceso) y Kissflow (automatización low-code).
