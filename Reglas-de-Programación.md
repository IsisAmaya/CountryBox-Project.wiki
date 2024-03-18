A continuación se definen varias reglas que deben ser aplicadas en el Proyecto de Django CountryBox

## Contenido

1. [Reglas para rutas](#Reglapararutas)
2. [Reglas para controladores](#Reglasparacontroladores)
3. [Reglas para vistas](#Reglasparavistas)
4. [Reglas para modelos ](#Reglasparamodelos )
5. [Otros](#Otros)
6. [Bibliografia](#Bibliografia)

### Reglas para rutas

- Toda ruta debe estar asociada a un controlador (views.py)

- Se utilizara el patron de diseño de "tienda departamental" para las URl's

~~~
#Example
http://site.com/<section>/<sub-section>/<item>
~~~

- Los nombres de las rutas utilizaran la convención de snake_case y deben ser lo mas explicitos posibles.

~~~
# This is not right:
path('products/create', ProductCreateView.as_view(), name='formU'),

# Now this is better:
path('products/create', ProductCreateView.as_view(), name='form_user'),
~~~

### Reglas para controladores

- Solo se utilizaran funciones para los controladores (Class Based View)

- Si la clase que estás creando está relacionada con una vista, asegúrate de incluir "View" al final de su nombre.

- El primer parámetro en una función de controlador (views.py) debe ser request.

### Reglas para vistas

- Toda vista debe extender del base.html

~~~
{% extends 'pages/base.html' %}
    ...
~~~

- Todos los templates deben ser archivos HTML

- Se usa Bootstrap como herramienta para darle estilo css a los templates de HTML

- Cuando se este utilizando el código de plantilla de Django coloque un espacio entre las llaves y el contenido de la etiqueta.

~~~
# Not like this:
{{foo}}

# Do this:
{{ foo }}
~~~

- Cuando se deba usar un recurso estático en el HTML se debe invocar

~~~
# Example
{% load static %}
<img src="{% static 'my_app/example.jpg' %}" alt="My image">
~~~


### Reglas para modelos 

- La clase Meta debería aparecer después de definir los campos. 
Coloque una sola línea en blanco para separar los campos y la definición de clase. 

- El orden de las clases internas del modelo y los métodos estándar debe ser:
    - Todos los campos de la base de datos
    - Clase Meta
    - def str()
    - def save()
    - def get_absolute_url()
    - Cualquier método personalizado

~~~
# Not like this example:
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
    class Meta:
        verbose_name_plural = 'people'

# This is not the right way either
class Person(models.Model):
    class Meta:
        verbose_name_plural = 'people'

    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)

# This is the way to do it:
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)

    class Meta:
        verbose_name_plural = 'people'
~~~

- Siempre se debe definir un largo máximo de 255 caracteres para los atributos que son CharField.

~~~
# Example
class Product(models.Model):
    name = models.CharField(max_length=255)
    ...
~~~

- Cada modificación efectuada en el archivo models.py debe ir acompañada por la correspondiente migración en la base de datos, utilizando los comandos makemigrations y migrate.

- Los nombres de los modelos utilizan la convencion de CapWords. E.j.  User, Permission, ContentType, etc.

- Para los nombres de los atributos usa la convecion de snake_case. E.j. first_name, last_name, etc.

~~~
# Example
class Company(models.Model):
    name = models.CharField(max_length=30)
    vat_identification_number = models.CharField(max_length=20)
~~~

### Otros

- Refactorice líneas repetidas de código en funciones/clases reutilizables y guárdelas en el archivo utils.py (cree un archivo uilts.py donde guarde todo el código común/reutilizable)


## Bibliografia

* [Coding Style For Django](https://gist.github.com/TechRancher/6440451a05797d8e1c61642347ca6b69)
* [Guideline/Coding Standard for Django Application](https://horaon.medium.com/guide-line-for-django-application-e1a1c075aeed)
* [Django Tips #22 Designing Better Models](https://simpleisbetterthancomplex.com/tips/2018/02/10/django-tip-22-designing-better-models.html)

