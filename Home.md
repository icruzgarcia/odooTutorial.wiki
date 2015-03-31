Trabajando con Odoo

Para poder empezar a trabajar en Odoo necesitaremos algunas cosas antes. Lo primero es un versión de Odoo, puede ser desde una máquina virtual o desde el programa portable GreenOdoo. Lo segundo es un IDE para poder manipular los ficheros de Odoo, en este caso utilizaremos PyCharm de JetBrains. Una vez instalada la máquina virtual o el portable y el IDE, procederemos.

Construyendo un sitio web

1º  Creamos la carpeta academy en my-modules donde vamos a trabajar.  Para ello tendremos que situarnos en la carpeta sources de Odoo en el terminal y realizar el siguiente comando:

	cd ..\runtime\python\python-oe.exe odoo.py scaffold Academy my-modules.

Crearemos la carpeta con todo dentro para poder trabajar.

2º  Modificamos el __init__.py  para que Odoo  pueda encontrar los controladores. Aparte hay que darle una ruta accesible al controlador. Quedaría algo así.
/__init__.py
from . import controllers

/controllers.py
from openerp import http

class Academy(http.Controller):
	@http.rout(‘/academy/academy/’, auth=’public’)
	Def index(self, **kw):
		Return “Hola mundo”

Si ahora paramos el servidor de Odoo y lo volvemos a iniciar, entrando en la ruta localhost:8069/academy/academy debería aparecer   “Hola mundo”.

3º  Ahora crearemos una plantilla para añadir datos. Lo haremos en el template.xml y nos aseguramos de utilizarlo en el controllers.py.

/templates.xml

<openerp>
    <data>
        <template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
                <p><t  t-esc=”teachers”/></p>
            </t>
        </template>
    </data>
</openerp>

/controllers.py

from openerp import http


class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        Teachers = http.request.env['academy.teachers']
        return http.request.render('academy.index', {
            'teachers': [“Diana Padilla”,”Jody Caroll”,”Lester Vaughn”],
        })

4º Ahora utilizaremos las bases de datos de Odoo para almacenar datos y mostrarlo. Para ello tendremos que utilizar el Demo.xml para guardar los datos, darle acceso a Odoo a estos datos en el __openrp__.py y acceso a los mismos en fichero de seguridad y a su vez, acceder a estos datos mediante un bucle en el template y en el controller.

/demo.xml	
<openrp>
 <data>
<record id="padilla" model="academy.teachers">
            <field name="name">Diana Padilla</field>
        </record>
        <record id="carroll" model="academy.teachers">
            <field name="name">Jody Carroll</field>
        </record>
        <record id="vaughn" model="academy.teachers">
            <field name="name">Lester Vaughn</field>
        </record>
    </data>
</openerp>

/__openrp__.py
'data': [
        'security/ir.model.access.csv',
        'templates.xml',
        'demo.xml',
    ],


/security/ir.model.access.csv

id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_academy_teachers,access_academy_teachers,model_academy_teachers,,1,0,0,0

/templates.xml
<openerp>
    <data>
        <template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
                <p><t t-esc="teacher.id"/> <t t-esc="teacher.name"/></p>
            </t>
        </template>
    </data>
</openerp>

/controllers.py

from openerp import http


class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        Teachers = http.request.env['academy.teachers']
        return http.request.render('academy.index', {
            'teachers': Teachers.search([])
        })


Con esto nos mostraría lo mismo que el paso anterior pero esta vez tendremos los datos recogidos y enumerados en un base de datos para su ampliación más adelante


Construyendo un tema

Teniendo instalado ya lo anterior (Odoo y PyCharm) procederemos a crear un tema para ver nuestra página.

1º  Crearemos una carpeta dentro de los addons de Odoo de la siguiente manera:
	cd .\runtime\python\python-oe.exe odoo.py scaffold –t  theme “Dummy Theme” addons

Esto creará la carpeta donde vamos a trabajar con nuestro tema.
2º  Creamos el archivo \pages.xml y escribimos lo siguiente para mostrar una página en blanco donde realizaremos el tema: 

<openrp>
<data>
<template id=”website.hello” name=”homepage” page=”true”>
<t t-call=”website.layout”>
<div id=”wrap” class=”oe_structure oe_empty”></div>
</t>
</template>
</data>
</openrp>

3º Una vez visualizada la página en blanco en localhost:8069/page/hello procedemos añadirle algo de contenido para mostrar si funciona correctamente:
<openrp>
<data>
<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
            <section>
                <div class="container">
                    <div class="row">
                        <h1>Aquí tu contenido</h1>
                        <p>¿No es increíble editar todo línea a línea?</p>
                        <hr/>
                    </div>
                </div>
            </section>
        </div>
    </t>
</template>
</data>
</openrp>

4º Una vez comprobado que funciona la inserción de texto en la página, vamos a poner esta  en el menú. Lo siguiente que se va a mostrar se puede escribir al final de /pages.xml pero antes de las etiquetas data y openrp.

<record id="hello_menu" model="website.menu">
    <field name="name">Hola</field>
    <field name="url">/page/hello</field>
    <field name="parent_id" ref="website.main_menu"/>
    <field name="sequence" type="int">20</field>
</record>


5º Procedemos a crear una hoja de estilo para la página y poner en práctica los temas. Creamos un directorio en dummy_theme llamado /static/styles y dentro creamos el archivo custom.css. A este le añadimos lo siguiente para modificar todas las etiquetas h1 y añadimos un color de fondo.

h1 {
    color: red;
}
span {
    border: 2px solid black;
    background-color: green;
}

Tendremos que añadir este archivo al /pages.xml de la siguiente manera para que lo utilice en la página, en cualquier parte del pages.xml pero antes de las etiquetas data y openrp: 

<template id="dummy_theme_asset" name="website assete for Dummy theme" inherit_id="website.theme">
    <xpath expr="." position="inside">
        <link rel="stylesheet" href="/dummy_theme/static/style/custom.css"/>
    </xpath>
</template>

6º Después de comprobar que se colorea el fondo y los h1, pasaremos a colorear divs individualmente. Añadimos una nueva sección en pages.xml justo debajo de la primera que hicimos y añadiremos en el css los colores o estilos que nosotros deseemos.

/pages.xml
<section>
    <div class="container">
        <div class="row">
            <div class="alert alert-primary" role="alert">
                <a href="#" class="alert-link">...</a>
            </div>
            <div class="col-md-6 bg-blue">
                <h2>AZUUUL<h2>
            </div>
            <div class="col-md-6 bg-green">
                <h2>VEEERDEEE</h2>
            </div>
        </div>
    </div>
</section>

/custom.css
.bg-blue { background: blue; }
.bg-green { background: green; }

.h2 { color: white; }

Como vemos, ponemos el fondo del h2 azul en azul y el verde de verde y las letras de color blanco. Apreciamos que funciona en localhost:8069/page/hello 


Construyendo un módulo

1º Creamos la carpeta openacademy en la carpeta \source\addons donde vamos a trabajar y crear el módulo de la siguiente manera

cd .\runtime\python\python-oe.exe odoo.py scaffold modulo openacademy

2º Creamos los archivos: __openrp__.py, __init__.py, controllers.py, demo.xml, models.py, ir.model.access.csv, templates.xml.

Para escribir esos archivos utilizaremos de base los que hemos ido creando hasta ahora. Cada uno de ellos ocuparía más o menos una hoja de Word así que pondré el link al tutorial de Odoo pues esos archivos están bien. Solo habría que descomentar completamente  controllers.py, demo.xml, models.py y templates.xml .

https://www.odoo.com/documentation/8.0/howtos/backend.html

3º Comprobamos la creación en  http://127.0.0.1:8069/openacademy/openacademy
Si todo va bien deberíamos de ver lo que hemos escrito en templates.xml o controllers.py

