**_<h1 align="center">:vulcan_salute: Datos de Usuarios Fake Json :computer:</h1>_**

**<h3>:blue_book: Contexto</h3>**

<p>El archivo <b>usuarios.json</b> sirve como <b>fuente de datos fake</b> para pruebas y demos de consumo de APIs REST.</p>
<p>La idea es exponer este JSON a través de su URL (por ejemplo usando el enlace <b>Raw</b> de GitHub) y consumirlo desde una aplicación Android con <b>Retrofit, ViewModel y LiveData</b>, simulando un servicio de noticias en producción.</p>

**<h3>📁 Estructura del Código Json:</h3>**

```JSON
[
  {
    "id": 1,
    "name": "Juan Pérez",
    "email": "juan.perez@example.com"
  },
  {
    "id": 2,
    "name": "María López",
    "email": "maria.lopez@example.com"
  },
  {
    "id": 3,
    "name": "Carlos Hernández",
    "email": "carlos.hernandez@example.com"
  },
  {
    "id": 4,
    "name": "Ana Rodríguez",
    "email": "ana.rodriguez@example.com"
  },
  {
    "id": 5,
    "name": "Pedro González",
    "email": "pedro.gonzalez@example.com"
  },
  {
    "id": 6,
    "name": "Laura Martínez",
    "email": "laura.martinez@example.com"
  },
  {
    "id": 7,
    "name": "Felipe Castillo",
    "email": "felipe.castillo@example.com"
  },
  {
    "id": 8,
    "name": "Camila Rivas",
    "email": "camila.rivas@example.com"
  },
  {
    "id": 9,
    "name": "Javier Silva",
    "email": "javier.silva@example.com"
  },
  {
    "id": 10,
    "name": "Daniela Fuentes",
    "email": "daniela.fuentes@example.com"
  }
]
```