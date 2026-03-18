Catálogo Interactivo de Productos Tecnológicos con Flet

Aplicación desarrollada en Python utilizando Flet, la cual permite mostrar un catálogo de productos tecnológicos mediante componentes reutilizables y un modelo de datos estructurado con dataclass.

Este proyecto corresponde al Proyecto Integrador de la Unidad 2.

Objetivo del proyecto

Construir una aplicación visual que muestre diferentes productos tecnológicos utilizando:

Un modelo de datos organizado

Un componente reutilizable

Interfaz gráfica moderna

Esto permite evitar la repetición de código y mejorar la escalabilidad del sistema.

🖥 Descripción general

La aplicación incluye:

Título principal (Apple Store)

Tarjetas dinámicas de productos

Imagen del producto

Nombre y descripción

Precio destacado

Botón de favoritos (corazón interactivo ❤️)

Botón de agregar al carrito

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/ae962da6-8e43-4174-a4a1-25e34db62d08" />


⚙ Paso 1: Configuración del entorno

Se creó la carpeta del proyecto:

catalogo-apple

Se generó un entorno virtual:

python -m venv venv

Se activó el entorno:

venv\Scripts\activate

Esto permite trabajar de forma aislada con las librerías necesarias.

📦 Paso 2: Instalación de Flet

Se instaló la librería principal del proyecto:

pip install flet

Flet permite crear aplicaciones web usando Python sin necesidad de HTML, CSS o JavaScript.

🗂 Paso 3: Estructura del proyecto

El proyecto quedó organizado de la siguiente forma:

catalogo-apple/

assets/
   producto1.jpg
   producto2.jpg
   producto3.jpg
   producto4.jpg
   producto5.jpg

main.py
requirements.txt
README.md

La carpeta assets contiene las imágenes utilizadas en las tarjetas.

🧩 Paso 4: Creación del componente reutilizable

Se desarrolló una clase llamada TarjetaProducto, la cual representa visualmente cada producto.

Esta clase recibe un objeto tipo Producto y construye la tarjeta completa.

Incluye:

Imagen

Nombre

Descripción

Precio

Botón de favorito con interacción

Botón de acción


<img width="306" height="375" alt="image" src="https://github.com/user-attachments/assets/d1496039-c98e-4897-b5c9-21e872d3505c" />



Código implementado:

class TarjetaProducto(ft.Container):
    def __init__(self, producto: Producto):
        super().__init__()

        self.width = 260
        self.padding = 15
        self.border_radius = 15
        self.bgcolor = ft.Colors.WHITE

        self.shadow = ft.BoxShadow(
            blur_radius=12,
            spread_radius=1,
            color=ft.Colors.BLACK12
        )

        self.heart_filled = False

        def toggle_heart(e):
            self.heart_filled = not self.heart_filled
            heart_icon.icon = ft.Icons.FAVORITE if self.heart_filled else ft.Icons.FAVORITE_BORDER
            heart_icon.update()

        heart_icon = ft.IconButton(
            icon=ft.Icons.FAVORITE_BORDER,
            on_click=toggle_heart,
            icon_color=ft.Colors.RED
        )

        self.content = ft.Column(
            spacing=10,
            controls=[
                ft.Image(src=producto.ruta_imagen, width=230, height=140),
                ft.Text(producto.nombre, size=18, weight=ft.FontWeight.BOLD),
                ft.Text(producto.descripcion, size=13, color=ft.Colors.GREY_700),
                ft.Text(f"${producto.precio}", size=16, weight=ft.FontWeight.BOLD, color=ft.Colors.GREEN),
                ft.Row(
                    alignment=ft.MainAxisAlignment.SPACE_BETWEEN,
                    controls=[
                        heart_icon,
                        ft.Button("Agregar al carrito")
                    ]
                )
            ]
        )
📊 Paso 5: Modelo de datos con dataclass

Se utilizó dataclass para estructurar la información de los productos:

from dataclasses import dataclass

@dataclass
class Producto:
    id: int
    nombre: str
    descripcion: str
    precio: float
    ruta_imagen: str

Esto permite manejar los datos de forma más clara y organizada.

Los productos se definen así:

productos = [
    Producto(1, "iPhone 15", "Teléfono calidad precio", 15000, "producto1.jpg"),
    Producto(2, "MacBook Neo", "Laptop ligera con chip M2", 12900, "producto3.jpg"),
    Producto(3, "iPad Pro", "Tablet potente para estudio", 10000, "producto2.jpg"),
    Producto(4, "Apple Watch", "Reloj inteligente", 5000, "producto4.jpg"),
    Producto(5, "AirPods Pro", "Audífonos inalámbricos", 5700, "producto5.jpg"),
]
🖥 Paso 6: Construcción de la interfaz

En el archivo principal se arma toda la aplicación:

def main(page: ft.Page):

    page.title = "Apple Store"
    page.bgcolor = ft.Colors.BLUE_100
    page.padding = 20

    titulo = ft.Text(
        "Apple Store",
        size=32,
        weight=ft.FontWeight.BOLD,
        color=ft.Colors.BLUE_900
    )

    tarjetas = [TarjetaProducto(p) for p in productos]

    grid = ft.Row(
        wrap=True,
        spacing=20,
        run_spacing=20,
        controls=tarjetas
    )

    page.add(titulo, grid)
▶ Ejecución del proyecto

Para ejecutar la aplicación:

python main.py

Configuración para ejecución en navegador:

ft.app(
    target=main,
    assets_dir="assets",
    port=8550,
    host="0.0.0.0",
    view=ft.WEB_BROWSER
)

Esto permite abrir la app desde cualquier dispositivo en la misma red.


<img width="1356" height="376" alt="image" src="https://github.com/user-attachments/assets/8deb25e0-c86c-40e2-a977-5c39f01f9c25" />


📄 requirements.txt
flet
🛠 Tecnologías utilizadas

Python

Flet

Dataclass

Visual Studio Code

