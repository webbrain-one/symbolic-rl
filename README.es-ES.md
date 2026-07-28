# Aprendizaje por Refuerzo Simbólico mediante Programación Lógica Inductiva

## Sobre el proyecto

Hemos desarrollado ILP(RL), un nuevo método de aprendizaje por refuerzo (RL) mediante la aplicación de Programación Lógica Inductiva (ILP) basada en ASP en RL.

Este proyecto se lleva a cabo para los [MSc Individual Projects](https://www.doc.ic.ac.uk/lab/msc-projects/ProjectsGuide.html) en Ciencias de la Computación en el [Imperial College London](http://www.imperial.ac.uk/computing/).

**El informe completo se puede encontrar [aquí](https://github.com/921kiyo/Symbolic_RL/blob/master/report.pdf).**

## Resumen
El Aprendizaje por Refuerzo (RL) ha sido aplicado y ha demostrado ser exitoso en muchos dominios. Sin embargo, la mayoría de los métodos de RL actuales enfrentan limitaciones, concretamente: baja eficiencia de aprendizaje, incapacidad para utilizar el razonamiento abstracto e incapacidad de transferencia de aprendizaje a entornos similares. Para abordar estas deficiencias, presentamos un nuevo enfoque de aprendizaje llamado ILP(RL). ILP(RL) se basa en la [Programación Lógica Inductiva (ILP)](https://www.doc.ic.ac.uk/~shm/ilp.html) y la [Programación de Conjuntos de Respuestas (ASP)](https://en.wikipedia.org/wiki/Answer_set_programming), y aprende una transición de estado mediante ILP y navega a través de un entorno utilizando ASP. ILP(RL) aprende un concepto general de una transición de estado, llamado hipótesis en un entorno, y genera un plan para una secuencia de acciones hacia un destino. La hipótesis aprendida es altamente expresiva y transferible a un entorno similar. Si bien existen varios trabajos previos que intentan incorporar la representación simbólica a los problemas de RL para lograr un aprendizaje eficiente, no ha habido ningún intento de aplicar ILP basada en ASP en un problema de RL. Evaluamos ILP(RL) en varios entornos de laberintos simples y demostramos que ILP(RL) encuentra una política óptima más rápido que Q-learning. También demostramos que la transferencia de aprendizaje de la hipótesis aprendida mejora con éxito el aprendizaje en un entorno nuevo pero similar. Aunque este marco preliminar de ILP(RL) presenta limitaciones de escalabilidad y flexibilidad, los resultados de las evaluaciones son prometedores y abren una vía para futuras líneas de investigación.

## Marco de trabajo ILP(RL)
![ILP(RL) Framework Overview](https://github.com/921kiyo/Symbolic_RL/blob/master/report/figures/architecture.png)

La arquitectura general de ILP(RL) se muestra en la figura anterior. ILP(RL) consta principalmente de dos componentes: aprendizaje inductivo con [ILASP(Inductive Learning of Answer Set Programs)](http://ilasp.com/) y planificación con ASP.

El primer paso es el aprendizaje inductivo con ILASP. Un agente interactúa con un entorno desconocido y recibe experiencias de transición de estado como ejemplos dependientes del contexto. Junto con el conocimiento previo predefinido y el sesgo del lenguaje, estos ejemplos se utilizan para aprender inductivamente y mejorar las hipótesis de forma iterativa, las cuales son funciones de transición de estado en el entorno.

El segundo paso es la planificación con ASP. La interacción con el entorno proporciona al agente información sobre el entorno, como la ubicación de las paredes o un estado terminal. El agente recuerda esta información como conocimiento previo o contexto de los ejemplos dependientes del contexto y, junto con las hipótesis aprendidas, las utiliza para crear un plan de acción resolviendo un programa ASP. El plan es una secuencia de acciones y guía al agente en el entorno.

El agente ejecuta iterativamente este ciclo para aprender y mejorar tanto las hipótesis como la planificación de acciones.

## Implementación de ILP(RL)
![ILP(RL) dataflow](https://github.com/921kiyo/Symbolic_RL/blob/master/report/figures/ILPRL_dataflow.png)
Dividimos nuestra implementación del esquema de diseño en tres componentes de software independientes: el Motor ILP(RL), la Plataforma de Entorno y el Motor de Evaluación. La descripción general de nuestra implementación de software se muestra en el diagrama de flujo de datos de la figura anterior.

El Motor ILP(RL) es nuestro marco principal mostrado en Framework. El controlador principal construye los archivos necesarios, como una tarea de aprendizaje y un programa ASP, y gestiona las comunicaciones enviando entradas y salidas entre software y librerías de terceros, así como ejecutando sus programas: ILASP, Clingo y la plataforma de entorno, que incluye el [Video Game Definition Language (VDGL)](http://www.gvgai.net/vgdl.php) y OpenAI Gym. El controlador principal también es responsable de las operaciones de E/S para los ejemplos dependientes del contexto y el conocimiento previo, los cuales se acumulan en archivos de texto. El Eval Driver es otro script de Python que ejecuta la evaluación de ILP(RL), así como un algoritmo de RL de referencia para las evaluaciones. Finalmente, todos los resultados del aprendizaje inductivo con ILASP, la planificación ASP y la evaluación se registran en la carpeta Logging.

## Instalación y Dependencias
Para ejecutar ILP(RL), necesita las siguientes dependencias:

- Python 3
- [Clingo5](https://github.com/potassco/clingo)
- [ILASP2i](https://sourceforge.net/projects/spikeimperial/files/ILASP/)
- [py-vdgl](https://github.com/rubenvereecken/py-vgdl)
- [OpenAI Gym](https://github.com/openai/gym)

### Crear Entorno Virtual

El primer paso es instalar *virtualenv*.

```pip install virtualenv```

Lo siguiente es inicializar el entorno virtual con:

```virtualenv -p python3 venv```

Acceda al virtualenv:

```source venv/bin/activate```

Instale todas las dependencias dentro del entorno virtual:

```pip install -r requirements.txt```
