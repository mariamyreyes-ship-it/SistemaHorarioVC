# Sistema de Horarios MVC 
Este es un sistema web desarrollado en C# .NET Avanzado bajo el patrón arquitectónico Model-View-Controller (MVC). El objetivo principal de la aplicación es gestionar eficientemente la programación de horarios académicos, permitiendo la administración integral de asignaturas, aulas, docentes, grupos y sus respectivos cruces de horarios.
## Características del Proyecto
Arquitectura Limpia (MVC): Separación clara entre modelos de datos, lógica de negocio en controladores y vistas dinámicas con Razor Pages.
Persistencia de Datos: Uso de Entity Framework Core mediante el enfoque Code-First, permitiendo el aprovisionamiento y migraciones automatizadas de la base de datos.
CRUDs Completos: Operaciones completas de creación, lectura, actualización y eliminación (Create, Read, Update, Delete) en cada uno de sus módulos principales.
Validación del Lado del Servidor y Cliente: Validación rigurosa de modelos utilizando Data Annotations y scripts parciales de validación en el cliente.
##  Estructura del Código
La solución está organizada de la siguiente manera dentro del ecosistema de .NET:
```text
SistemaHorariosMVC/
│
├── Controllers/              # Controladores que manejan la lógica de la aplicación
│   ├── AsignaturasController.cs
│   ├── AulasController.cs
│   ├── DocentesController.cs
│   ├── GruposController.cs
│   ├── HomeController.cs
│   └── HorariosController.cs
│
├── Data/                     # Contexto de Base de Datos (Entity Framework)
│   └── ApplicationDbContext.cs
│
├── Migrations/               # Historial de migraciones Code-First
│
├── Models/                   # Modelos de dominio de la base de datos
│   ├── Asignatura.cs
│   ├── Aula.cs
│   ├── Docente.cs
│   ├── Grupo.cs
│   └── Horario.cs
│
├── ViewModels/  # Modelos específicos optimizados para la visualización de Horarios
│   └── HorarioViewModels.cs
│
├── Views/                    # Vistas Razor estructuradas por módulos
│   ├── Asignaturas/  # Vistas para el CRUD de Asignaturas (Index, Create, Edit)
│   ├── Aulas/                # Vistas para el CRUD de Aulas
│   ├── Docentes/             # Vistas para el CRUD de Docentes
│   ├── Grupos/               # Vistas para el CRUD de Grupos
│   ├── Horarios/             # Vistas para la gestión de Horarios
│   └── Shared/               # Diseños compartidos (_Layout.cshtml)
│
├── appsettings.json          # Configuración del entorno y cadenas de conexión
└── Program.cs        # Punto de entrada y configuración de servicios de la App
