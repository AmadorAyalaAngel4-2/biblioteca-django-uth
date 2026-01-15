📚 Biblioteca Django
Una aplicación web desarrollada en Django para la gestión integral de una biblioteca. Este sistema permite administrar libros, autores y préstamos, además de ofrecer herramientas de búsqueda avanzada y un panel de estadísticas en tiempo real.

🚀 Descripción del Proyecto
Este proyecto es un sistema de gestión bibliotecaria que facilita la visualización y filtrado del catálogo de libros. Sus principales funcionalidades incluyen:

Dashboard de Estadísticas: Visualización rápida del total de libros, autores, categorías y préstamos activos/retrasados.

Catálogo de Libros: Listado con filtros por categoría, autor, estado (disponible/prestado) y búsqueda por texto.

Gestión de Autores: Perfiles detallados de autores con métricas sobre sus obras y calificación promedio.

Búsqueda Avanzada: Herramienta para filtrar libros por múltiples criterios simultáneos (rango de fechas, precio, editorial, calificación mínima, etc.).

Top Charts: Secciones automáticas de "Libros Destacados" y "Últimas Novedades".

🛠 Tecnologías Utilizadas
Python 3.x - Lenguaje principal.

Django - Framework web backend.

SQLite - Base de datos por defecto (fácilmente escalable a PostgreSQL).

HTML5 / CSS3 - Estructura y diseño de plantillas (Templates).

Bootstrap (Recomendado/Asumido para el frontend).

⚙️ Instrucciones de Instalación
Sigue estos pasos para ejecutar el proyecto en tu entorno local:

Clonar el repositorio:

Bash

git clone <URL_DE_TU_REPOSITORIO>
cd BIBLIOTECA_DJANGO
Crear y activar un entorno virtual:

Bash

# En Windows
python -m venv venv
.\venv\Scripts\activate

# En macOS/Linux
python3 -m venv venv
source venv/bin/activate
Instalar dependencias:

Bash

pip install -r requirements.txt
Configurar la base de datos: Realiza las migraciones para crear las tablas necesarias.

Bash

python manage.py migrate
Crear un superusuario (Admin): Para acceder al panel de administración de Django.

Bash

python manage.py createsuperuser
Ejecutar el servidor:

Bash

python manage.py runserver
Visita http://127.0.0.1:8000/ en tu navegador.

📂 Estructura del Proyecto
Plaintext

BIBLIOTECA_DJANGO/
├── biblioteca_project/   # Configuración principal (settings, urls)
├── libros/               # Aplicación principal (views, models, forms)
│   ├── templates/        # Archivos HTML (inicio, listas, detalles)
│   ├── static/           # CSS, JS e imágenes estáticas
│   └── ...
├── media/                # Archivos subidos por usuarios (portadas, fotos autores)
├── venv/                 # Entorno virtual
├── manage.py             # Script de gestión de Django
├── .env                  # Variables de entorno
└── requirements.txt      # Lista de dependencias
✒️ Información del Autor
Amador Ayala Angel Alberto

Desarrollador Web Python/Django

Email: [a24311010@uthermosillo.edu.mx]

GitHub: [github.com/AmadorAyalaAngel4-2]