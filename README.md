
# Sistema de Biblioteca - Proyecto UNEMI

Este es mi proyecto para la Tarea 01 de Programación Orientada a Objetos. Hice un sistema sencillo para manejar los préstamos de libros en una biblioteca universitaria.

# Lo que se puede hacer con este programa es:

- Añadir libros nuevos al catálogo
- Registrar estudiantes
- Prestar libros (solo si están disponibles)
- Recibir devoluciones
- Ver qué libros tiene prestados un estudiante

# Organización del Código

POO-TAREA01-BIBLIOTECA-ROMAN-RUTH/
├── diagramas/
│ └── diagrama_clases.puml # Mi dibujo de cómo se relacionan las clases
├── modelo/
│ ├── biblioteca.py # El corazón del sistema
│ ├── estudiante.py # Datos del estudiante
│ ├── libro.py # Datos del libro
│ ├── persona.py # Información básica de cualquier persona
│ └── prestamo.py # Registro de préstamos
├── main.py # Ejemplo para probar el sistema
└── README.md

# Funciones de cada parte:

- **Persona**: guarda nombre, apellido y cédula.
- **Estudiante**: es una persona, pero con carrera universitaria.
- **Libro**: título, autor, ISBN y si está o no prestado.
- **Prestamo**: une un libro con un estudiante y anota las fechas.
- **Biblioteca**: conecta todo, registra libros y estudiantes, y controla los préstamos.

#Cómo funciona cuando ejecuto `main.py`

1. Creo la biblioteca.
2. Registro 3 libros y 2 estudiantes.
3. Hago algunos préstamos.
4. Intento prestar un libro que ya está prestado → el sistema me dice que no se puede.
5. Miro qué libros tiene prestados un estudiante.
6. Devuelvo un libro.
7. Verifico que ese libro ya está disponible otra vez.
8. Lo presto a otro estudiante.

Al hacer esta tarea, usé propiedades (@property) para mantener los datos protegidos. La clase Estudiante hereda de Persona así no repito código. También hice un diagrama UML con PlantUML para entender mejor las relaciones entre clases.