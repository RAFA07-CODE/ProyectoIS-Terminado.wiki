# Welcome to the ProyectoIS-Terminado wiki!

version 1.0.0


## Frontend (Cliente)
* Framework: React + Vite + TypeScript + TailwindCSS.
* Navegación con React Router.
* Componentes reutilizables: ProductList, ProductForm, ProductDetail.
* Comunicación API centralizada vía ProductService.ts.
* Validación de formularios con alertas de error visibles para el usuario.
* Nueva funcionalidad: Botón para descargar información de productos en PDF.
Cada producto tiene un botón "Descargar PDF" que genera un archivo con nombre, descripción y precio del producto usando la librería jsPDF.

## Backend (Servidor)
1. Node.js + Express + TypeScript.

2. Rutas RESTful completas para gestión de productos:
* GET /api/products
* GET /api/products/:id
* POST /api/products
* PUT /api/products/:id
* PATCH /api/products/:id
* DELETE /api/products/:id

3. Middleware handleInputErrors para validar entradas.
4. Validación con express-validator.

## Pruebas Automatizadas (Jest + Supertest)
Cada endpoint incluye pruebas de éxito y error. A continuación, se indican los códigos y mensajes comunes devueltos por el servidor:

### POST /api/products
Errores:
400 → El nombre de Producto no puede ir vacío
400 → El precio de Producto no puede ir vacío
400 → Precio no válido
Éxito:
201 → Producto creado

### GET /api/products
Éxito:
200 → Devuelve lista de productos
GET /api/products/:id
Errores:
400 → ID no válido
404 → Producto no encontrado
Éxito:
200 → Producto encontrado

### PUT /api/products/:id
Errores:
400 → ID no válido, name vacío, price inválido, availability no booleano
404 → Producto no encontrado
Éxito:
200 → Producto actualizado

### PATCH /api/products/:id
Errores:
400 → ID no válido
404 → Producto no encontrado
Éxito:
200 → Disponibilidad actualizada

### DELETE /api/products/:id
Errores:
400 → ID no válido
404 → Producto no encontrado
Éxito:
200 → Producto eliminado


# Nueva Funcionalidad: Descarga de Productos en PDF

## Descripción
Será agregado un botón en la vista de detalles de producto que permite descargar la información del producto en formato PDF. Esta funcionalidad mejora la usabilidad del sistema, permitiendo a los usuarios imprimir los detalles del producto fácilmente.

## Ubicación
Componente: ProductDetails.tsx

### Ruta: 
`client/src/components/ProductDetails.tsx`

## Tecnología utilizada
Librería: jsPDF

## Instalación:
`npm install jspdf`


## Implementación
Se agregó un botón que llama a la función handleDownloadPDF, la cual genera un archivo PDF con el nombre, precio y disponibilidad del producto.

## Fragmento de código relevante:
`import jsPDF from "jspdf"`

`const handleDownloadPDF = () => {`
    `const doc = new jsPDF()`
    `doc.text(`Nombre del producto: ${product.name}`, 10, 10)`
    `doc.text(`Precio: ${formatCurrency(product.price)}`, 10, 20)`
    `doc.text(`Disponible: ${product.availability ? "Sí" : "No"}`, 10, 30)`
    `doc.save(`${product.name}.pdf`)`
`}`


## Botón en la interfaz:
`<button`
    `onClick={handleDownloadPDF}`
    `className="text-green-600 hover:text-green-800"`
`>`
    `Descargar PDF`
`</button>`


## Resultado
Al hacer clic en el botón "Descargar PDF", el navegador descarga automáticamente un archivo con los datos del producto, nombrado como [NombreDelProducto].pdf.


## Beneficios
* Acceso rápido a información fuera de línea.
* Compatible con impresoras.
* Facilita compartir información por correo o mensajería.
* Útil para catálogos, reportes o cotizaciones.