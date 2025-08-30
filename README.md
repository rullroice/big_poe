Phishing Académico - Simulación Educativa con Flask
⚠️ Advertencia y Propósito Estrictamente Académico
Este proyecto ha sido desarrollado con fines exclusivamente educativos y de investigación en el campo de la ciberseguridad. Su único objetivo es demostrar y entender los mecanismos técnicos detrás de un ataque de phishing para poder identificarlo, prevenirlo y crear mejores defensas contra él.

ADVERTENCIA: Este código es una prueba de concepto para un entorno local y controlado. No debe ser utilizado bajo ninguna circunstancia para actividades maliciosas, ilegales o no éticas. El autor no apoya ni se hace responsable del mal uso de la información o el código aquí presentado.

Descripción del Proyecto
Esta es una simple aplicación web construida con Flask y SQLite que simula el comportamiento de una página de login maliciosa. El objetivo es capturar los datos ingresados por un usuario, junto con metadatos del navegador, y almacenarlos en una base de datos local para su posterior análisis.

La simulación está diseñada para que cualquier intento de login por parte de un usuario "víctima" falle, mostrándole un error de credenciales incorrectas, mientras que los datos son guardados exitosamente en segundo plano. Existe un acceso especial para poder visualizar los datos capturados.

Cómo Ejecutar en Local
Para levantar este proyecto en tu máquina local, necesitarás Python 3. Sigue estos pasos:

Clona el repositorio:

git clone [https://github.com/rullroice/big_poe.git](https://github.com/rullroice/big_poe.git)
cd big_poe

Crea un entorno virtual (recomendado):

python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

Instala las dependencias:

pip install -r requirements.txt

Ejecuta la aplicación Flask:

flask run

Abre tu navegador y navega a http://127.0.0.1:5000 para ver la página de login.

Funcionamiento de la Simulación
La lógica de la aplicación está diseñada para ser una simulación creíble:

Captura de Datos Universal: Todos los intentos de inicio de sesión, sin importar las credenciales, son capturados y guardados en la base de datos database.db.

Error Simulado para la Víctima: Para cualquier combinación de usuario y contraseña, la página mostrará un error de "El correo o la contraseña son incorrectos". Esto previene que el usuario sospeche que la página ha funcionado.

Acceso al Panel de Datos (Puerta Trasera): Para poder revisar los datos capturados en esta simulación, se ha habilitado un acceso especial. Ingresa las siguientes credenciales para ser redirigido al panel:

Usuario: admin@admin

Contraseña: admin

Campos Almacenados
El script guarda los siguientes campos en la base de datos local (database.db):

Datos ingresados por el usuario (ficticios):

username: El correo electrónico de prueba.

password: La contraseña de prueba.

<img width="1693" height="940" alt="Captura de pantalla 2025-08-30 163315" src="https://github.com/user-attachments/assets/88a2d6ec-6eac-49f7-ad2b-244bd3a33ed7" />

<img width="945" height="666" alt="Captura de pantalla 2025-08-30 163402" src="https://github.com/user-attachments/assets/1dd0b1a9-be03-4d54-b0c8-6c594c08565f" />

<img width="1295" height="831" alt="Captura de pantalla 2025-08-30 163516" src="https://github.com/user-attachments/assets/f6f29d04-9455-4f72-8de7-9abeae6d64a2" />

