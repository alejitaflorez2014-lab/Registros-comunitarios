SISTEMA DE INSCRIPCION A TALLERES COMUNITARIOS

OBJETIVO DEL PROYECTO
Este proyecto permite registrar personas interesadas en talleres comunitarios mediante un formulario web.
El sistema valida los datos del usuario, muestra mensajes de error o confirmacion y guarda los registros en una base de datos SQLite.

ESTRUCTURA DEL PROYECTO
sistema-inscripcion-talleres-db/
├── server.js
├── package.json
├── data/
│   └── inscripciones.db  (se crea automaticamente al ejecutar el servidor)
└── public/
    ├── index.html
    ├── estilos.css
    └── script.js

REQUISITOS
1. Tener instalado Node.js.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir una terminal en la carpeta del proyecto.
4. Ejecutar: npm install
5. Ejecutar: npm start
6. Abrir en el navegador: http://localhost:3000

QUE APRENDE EL ESTUDIANTE
- Estructura HTML de un formulario.
- Diseno visual con CSS.
- Captura de datos con JavaScript.
- Validaciones simples.
- Mensajes de error y confirmacion.
- Conexion entre frontend y backend.
- Guardado de datos en SQLite.
- Consulta y eliminacion de registros.

EXPLICACION DEL FUNCIONAMIENTO DEL CODIGO
1. `public/index.html` contiene el formulario de inscripcion y la zona donde se muestran los registros guardados.
2. `public/estilos.css` se encarga de la presentacion visual de la pagina.
3. `public/script.js` valida los datos en el navegador, envia las inscripciones al servidor, carga los registros y permite eliminar los que ya no se necesiten.
4. `server.js` recibe los datos desde el frontend, vuelve a validar la informacion, la guarda en SQLite y expone las rutas para listar o borrar inscripciones.
5. La base de datos SQLite se crea automaticamente en la carpeta `data/` cuando el servidor inicia por primera vez.

EVIDENCIAS DE PRUEBA
- Validar que el formulario no permita enviar el nombre vacio.
- Validar que el correo tenga formato correcto.
- Validar que la edad sea mayor o igual a 12 anos.
- Validar que el telefono tenga exactamente 10 digitos.
- Verificar que una inscripcion correcta se guarde y aparezca en la lista.
- Verificar que una inscripcion se pueda eliminar desde la interfaz.

NOTA PEDAGOGICA
El codigo incluye comentarios explicativos dentro de los archivos para que el docente pueda explicar linea por linea o por bloques detallados durante la clase.
