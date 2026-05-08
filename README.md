# Tienda CRUD de Productos

## Nombre del proyecto
Tienda CRUD de Productos

## Descripción
Aplicación web desarrollada con Django para gestionar productos almacenados en una base de datos MySQL llamada `tienda`.
Permite registrar, consultar, editar, ver detalle y eliminar productos desde una interfaz responsiva.

## Tecnologías utilizadas
- Python 3
- Django 5
- MySQL
- PyMySQL
- Bootstrap 5

## Funcionalidades
- Registrar nuevos productos.
- Consultar una lista de productos.
- Ver el detalle de cada producto.
- Editar productos existentes.
- Eliminar productos.
- Validación básica desde formularios de Django.

## Estructura general
- `manage.py`: punto de entrada del proyecto.
- `examenDiagnostico/settings.py`: configuración general y conexión a MySQL.
- `productos/models.py`: definición del modelo `Producto`.
- `productos/views.py`: lógica del CRUD.
- `productos/urls.py`: rutas de la aplicación.
- `productos/templates/`: plantillas HTML.

## Requisitos previos
- Python 3 instalado.
- MySQL en ejecución.
- Una base de datos llamada `tienda`.

## Instrucciones para ejecutar el proyecto
1. Crear la base de datos en MySQL:
```sql
CREATE DATABASE tienda CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. Clonar o abrir el proyecto en tu computadora.

3. Crear y activar un entorno virtual.

4. Instalar dependencias:
```bash
pip install -r requirements.txt
```

5. Ejecutar migraciones:
```bash
python manage.py makemigrations
python manage.py migrate
```

6. Crear un superusuario opcional para entrar al panel de administración:
```bash
python manage.py createsuperuser
```

7. Levantar el servidor:
```bash
python manage.py runserver
```

8. Abrir la aplicación en el navegador:
```bash
http://127.0.0.1:8000/
```

## Evidencias o capturas de pantalla
Agrega tus capturas reales dentro de una carpeta `docs/` y reemplaza los nombres sugeridos abajo.

- Listado de productos: `docs/captura-listado.png`
- Formulario de registro: `docs/captura-formulario.png`
- Edición de un producto: `docs/captura-edicion.png`
- Confirmación de eliminación: `docs/captura-eliminacion.png`

Si quieres dejar evidencia más clara, puedes agregar también:
- Pantalla de detalle del producto.
- Pantalla del panel de administración.

## Uso de inteligencia artificial
Sí. Se utilizó inteligencia artificial para apoyar la creación de la estructura base del CRUD, la documentación y la organización del proyecto.

## Notas de configuración
- La aplicación está configurada para usar la base de datos MySQL `tienda`.
- Los datos de conexión se encuentran en `examenDiagnostico/settings.py`.
- Si tu usuario o contraseña de MySQL son distintos, debes ajustar esa configuración antes de ejecutar las migraciones.

## Instrucciones para subir el proyecto a GitHub
Ejecuta estos comandos desde la carpeta raíz del proyecto:

```bash
git init
git add .
git commit -m "Proyecto CRUD de productos con Django y MySQL"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
```

Si GitHub te pide autenticación, inicia sesión con tu cuenta o usa un token de acceso personal.

## Recomendaciones antes de entregar
- Verifica que el servidor abra sin errores en `http://127.0.0.1:8000/`.
- Toma capturas del listado, alta, edición y eliminación.
- Sube las imágenes al repositorio junto con el README.
- Revisa que el nombre de la base de datos siga siendo `tienda`.
