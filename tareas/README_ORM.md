

# PRINCIPALES CONSULTAS DEL ORM PARA EL SHELL

## Acceder al Shell de Django
python manage.py shell


## Crear tarea

### Crear una tarea básica
tarea1 = Tarea.objects.create(
    titulo="Comprar víveres",
    descripcion="Comprar leche, pan y huevos",
    prioridad=2
)

### Crear con todos los campos
tarea2 = Tarea.objects.create(
    titulo="Reunión importante",
    descripcion="Preparar presentación para la reunión",
    prioridad=1,
    vigente=True,
    fecha_limite=date(2024, 12, 31)
)



## Ver tareas

### Obtener todas las tareas
todas_tareas = Tarea.objects.all()

### Obtener una tarea por ID
tarea = Tarea.objects.get(id=1)

### Obtener una tarea por título
tarea = Tarea.objects.get(titulo="Comprar víveres")

### Obtener o crear (útil para evitar duplicados)
tarea, creada = Tarea.objects.get_or_create(
    titulo="Tarea única",
    defaults={'descripcion': 'Descripción por defecto', 'prioridad': 3}
)


## Actualizar tareas

### Actualizar una tarea específica
tarea = Tarea.objects.get(id=1)
tarea.prioridad = 1
tarea.descripcion = "Descripción actualizada"
tarea.save()

### Actualizar múltiples tareas
Tarea.objects.filter(prioridad=3).update(prioridad=2)

### Marcar todas como no vigentes
Tarea.objects.all().update(vigente=False)


## Eliminar tareas

### Eliminar una tarea específica
tarea = Tarea.objects.get(id=1)
tarea.delete()

### Eliminar múltiples tareas
Tarea.objects.filter(vigente=False).delete()

### Eliminar todas las tareas
Tarea.objects.all().delete()
