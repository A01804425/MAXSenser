# MAXSenser
Repositorio con documentación y codigo utilizado para el medidor de signos vitales. Desarrollado por los autores José Andrés Gutiérrez Muñoz y Sergio Antonio Foyo Puga. Medidor desarrollado con apoyo del microcontrolador ESP-WROOM-32 DevKitC1, este utiliza sensores (véase la documentación para mas información) para medir temperatura, pulso, entre otros.

Este es un proyecto escolar por parte de la universidad Tecnologico de Monterrey, para la materia de Implementacion del Internet de las cosas.

Objetivo: Crear una alternativa para la medición de signos vitales que cualquier persona que la necesite pueda obtener fácilmente, ofreciendo varias posibilidades de uso para el usuario, con una interfaz interactiva con la que puede almacenar los datos de sus mediciones de forma segura.

Alcance: El dispositivo integra cinco sensores sobre un ESP-32 DevKitv1: tres para signos vitales, 1 para movimiento y 1 para calidad del aire. Estos sensores son sensores de precio bajo, por lo que no cuentan con la precisión que tendría un sensor de grado medico. No obstante, estos sensores son una alternativa asequible para que un usuario realice mediciones sin la necesidad de hacer una grande inversión.

No incluye:
- Valores precisos. Debido a la naturaleza del proyecto, los sensores son sensores para proyectos individuales, no aparatos de grado médico.
- Mediciones especializadas, como niveles hormonales o de glucosa, presión arterial, que necesita un brazalete y sensores distintos, entre otros.
- Instalación sencilla. Debido a la necesidad de mantener la privacidad y seguridad de los datos del usuario, este requiere de crear e instalar certificados para la validación de TLS.
- Factor de forma wearable. Los sensores ocupan un espacio amplio en la placa de pruebas, por lo que el tamaño del dispositivo es más grande que varios aparatos wearables, como el anillo Oura o el reloj Fitbit.

Dependencias (basadas en el montaje hecho):
- Windows Subsystem for Linux (sea Ubuntu o Ubuntu Pro).
- Mosquitto instalado en Windows (en el caso de necesitar hacer pruebas de publicación y suscripción no apegadas a Node-Red) y el subsistema de Linux para Windows (WSL).
- OpenSSL para WSL.
- Node.js, Node-red y el instalador de paquetes NPM instalados en el lado de Windows.
- XAMPP. MariaDB con el motor de almacenamiento InnoDB, PHP y Apache vienen incluidos.
- IDE de Arduino, con la placa para el ESP32 Dev Module y las bibliotecas de los sensores: SparkFun MAX3010x (MAX30105.h), OneWire, DallasTemperature, Adafruit MPU6050, Adafruit MLX90614, Adafruit Unified Sensor, ArduinoJson y MQTT (Joel Gaehwiler).
- Compilador y IDE de preferencia instalado, en este caso VSCode con MinGW para G++ y CMake.
- Framework Qt con los módulos Widgets, Sql y Network.
- Para la app en Android: Android Studio y un teléfono Android o emulador de Android de preferencia.

Sensores utilizados:
- MAX30102
- MPU6050
- MLX90614
- MQ135
- DS18B20 (sonda de 1 metro)

Microcontrolador utilizado:
- ESP32 DevKitv1
