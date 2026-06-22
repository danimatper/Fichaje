# Sistema de Fichaje y Control Horario (caso de estudio)

Aplicación web de control horario y fichaje de empleados desarrollada a medida para una pyme con varios centros de trabajo.

> Proyecto de cliente con código privado. Este repositorio documenta el proyecto (problema, solución y decisiones técnicas) sin exponer el código fuente ni datos reales, por motivos de confidencialidad. Las capturas usan datos de prueba y la marca aparece anonimizada.

## Capturas

Pantalla de fichaje (los empleados fichan con un PIN de 6 dígitos):

![Pantalla de fichaje por PIN](docs/captura-fichaje.png)

Panel de administración:

![Panel de administración](docs/captura-dashboard.png)

## El problema

La empresa necesitaba registrar las entradas y salidas de su personal de forma fiable y conforme a la normativa de registro de jornada, con el personal repartido en varios centros de trabajo. El control manual (en papel u hojas de cálculo) era lento, propenso a errores y difícil de auditar o exportar cuando hacía falta. Además, parte de la plantilla trabaja a veces fuera de la oficina, así que no bastaba con saber cuándo fichaba cada empleado, sino también desde dónde.

## La solución

Una aplicación web pensada para usarse tanto en un dispositivo fijo en cada centro (modo "kiosko") como por cada empleado:

- Fichaje rápido por PIN con un teclado numérico en pantalla, sin usuario ni contraseña para el día a día.
- Registro de la ubicación en el momento del fichaje (ver más abajo).
- Panel de administración para gestionar todo el sistema.
- Funcionamiento sin conexión (PWA con detección de estado online/offline), para que un corte de internet no impida fichar.

## Registro de ubicación, cuidando la privacidad

Como parte del personal trabaja fuera de la oficina, había que saber desde dónde se realizaba cada fichaje. La aplicación captura la ubicación solo en el instante exacto del fichaje, sin seguimiento continuo ni rastreo en segundo plano. Se guarda el lugar del registro de entrada o salida y nada más, lo que cubre la necesidad del cliente respetando la privacidad del trabajador.

## Por qué Supabase

La empresa no dispone de servidores propios ni de un equipo para mantenerlos. Montar y administrar un backend tradicional (servidor, base de datos, copias de seguridad, parches de seguridad) habría supuesto un coste y un mantenimiento difíciles de justificar para el tamaño del proyecto.

Por eso elegí Supabase: aporta base de datos PostgreSQL gestionada, autenticación y API listas para usar, sin contratar ni mantener un servidor. Así conseguí un backend sólido y seguro de forma rápida y económica, dedicando el esfuerzo a resolver el problema del cliente en lugar de a administrar infraestructura.

## Funcionalidades

Para empleados:

- Fichaje de entrada y salida por PIN con teclado numérico.
- Registro de la ubicación en el momento de fichar.
- Consulta de su propia jornada.

Panel de administración:

- Dashboard con el resumen del día (empleados activos, en jornada, fichajes e incidencias).
- Empleados: alta, baja y gestión del personal.
- Gestión de PIN: asignación y cambio de los códigos de fichaje.
- Jornadas y fichajes: histórico de registros con su ubicación.
- Incidencias y correcciones: gestión de errores u olvidos de fichaje.
- Exportaciones: descarga de los registros para nóminas o inspecciones.
- Auditoría: traza de cambios para garantizar la integridad de los datos.
- Centros: gestión de los distintos centros de trabajo.

## Stack

- Frontend: React + TypeScript + Vite
- Interfaz: shadcn/ui (Radix) + Tailwind CSS
- Backend: Supabase (PostgreSQL + Auth)
- Datos en cliente: TanStack React Query
- Formularios y validación: React Hook Form + Zod
- PWA instalable con soporte offline
- Despliegue: Vercel

## Mi rol

Diseño y desarrollo de la aplicación de principio a fin: toma de requisitos con el cliente, modelado de datos, elección de la arquitectura (incluida la decisión de usar Supabase y el enfoque de geolocalización solo en el momento del fichaje), desarrollo de la interfaz y del panel de administración, y despliegue. La aplicación está en uso real en la empresa.
