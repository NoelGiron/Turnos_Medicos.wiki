# Enunciado
En una clínica médica de atención general, los pacientes solían hacer fila desde
temprano para obtener un turno, pero debido a la alta demanda, se ha decidido
digitalizar el sistema de gestión de turnos. Usted, como desarrollador, debe crear una
aplicación sencilla utilizando Tkinter que permita registrar, visualizar y atender a los
pacientes en el orden en que llegaron.

## Especificaciones
* Usar estructuras de datos dinámicas para gestionar la cola de turnos de
pacientes
* Implementar una interfaz gráfica con Tkinter para interactuar con el sistema de
turnos
* Aplicar el concepto de cola (FIFO) para administrar el orden de atención.
* Utilizar Graphviz para representar visualmente la estructura de la cola de
pacientes.

Cada turno registrado debe incluir el nombre del paciente, edad, y especialidad médica
requerida. Las especialidades médicas se atienden en tiempos distintos, y la atención
seguirá una lógica FIFO.
Al momento de atender a un paciente, se extraerá su turno de la cola y se mostrará la
información correspondiente. Si no hay pacientes en espera, el sistema deberá indicar
que no hay turnos pendientes.
Los tiempos de atención por especialidad serán los siguientes:

| Especialidad    | Tiempo estimado |
|:----------------|:----------------|
| Medicina General| 10 minutos      |
| Pediatría       | 15 minutos      | 
| Ginecología     | 20 minutos      | 
| Dermatología    | 25 minutos      | 

El sistema deberá calcular el tiempo total estimado para cada paciente, considerando
tanto el tiempo de atención como el tiempo de espera en la cola.
Además, la aplicación deberá representar visualmente en Graphviz el estado de la cola
de turnos en tiempo real.

