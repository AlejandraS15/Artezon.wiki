# Reglas de programación – Artezon

### Reglas para Modelos
- Todo modelo debe heredar de 'models.Model'.
- Usar nombres de campos descriptivos.
- Cada modelo debe tener un método '__ str __'.

### Reglas para Vistas
- Toda vista debe extender de 'base.html'.
- Las vistas deben estar organizadas en 'views.py'.
- Usar 'class-based views' cuando sea posible.

### Reglas para Rutas
- Toda ruta debe estar asociada a una vista.
- No dejar rutas huérfanas.
- Organizar las rutas en 'urls.py' por aplicación.

### Reglas para Templates
- Todos los templates deben ser '.html'.
- Usar '{% extends 'base.html' %}'.
- Separar bloques en '{% block content %} ... {% endblock %}'.
