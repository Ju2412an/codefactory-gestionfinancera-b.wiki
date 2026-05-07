### 1. Entrega #1 Corregida

## a) BPMN

<img width="1220" height="758" alt="BPMN" src="https://github.com/user-attachments/assets/d44b878e-2191-4bc3-893f-b06f367bec9c" />

Link del archivo: https://drive.google.com/drive/folders/1TBbnJCSs1ey0d6sUoBPU_AVle1Sbs9YD?usp=drive_link

## b) Diagrama de clases

<img width="1280" height="964" alt="DiagramaClase" src="https://github.com/user-attachments/assets/b7103afd-f9fb-4c64-9c62-e45a7824f353" />

[FinanzApp_DiagramaClases .drawio](https://github.com/user-attachments/files/27466859/FinanzApp_DiagramaClases.drawio)

## Modelo Verbal

<img width="993" height="720" alt="ModeloVerbal" src="https://github.com/user-attachments/assets/f601063e-4fb6-4833-a479-7e2de8b61d28" />

## User Story Mapping

<img width="1450" height="721" alt="UserStoryMap" src="https://github.com/user-attachments/assets/ba760524-fccb-4198-be01-2e1c11819efd" />

## Historias de Usuario Corregidas

<img width="720" height="866" alt="HU" src="https://github.com/user-attachments/assets/d6340b5c-a4ba-40fd-bae0-71899cbb7eca" />

<img width="720" height="843" alt="Hu2" src="https://github.com/user-attachments/assets/55e4864a-70cd-4150-9893-1337608df023" />


### Acceso al Devops

https://dev.azure.com/AyDSistemasCodeFactory2026-2/Pruebadeanalisis

### 2. Diagrama de actividades

## Diagrama de actividades - HU-03 Registrar ingresos

<img width="1600" height="720" alt="DiagramaActividades HU03" src="https://github.com/user-attachments/assets/32d634c1-7049-4121-a535-d72c9deab7bd" />

## Diagrama de actividades - HU-04 Registrar gastos

<img width="1600" height="720" alt="DiagramaActividades HU04" src="https://github.com/user-attachments/assets/80b4401b-fed4-44e6-88a3-0e0bcdf5cc2d" />

## Diagrama de actividades HU-05 Crear categoría

<img width="1600" height="720" alt="DiagramaActividades HU05" src="https://github.com/user-attachments/assets/575cc30e-a4c4-435a-b1e6-66aa33eb5233" />

### 3. Selección de arquitectura

En este proyecto se seleccionó la arquitectura por capas debido a que era la estructura con la que el equipo tenía mayor experiencia y conocimiento. Esto permitió desarrollar el sistema de una manera más organizada y sencilla. Además, esta arquitectura facilita la separación de responsabilidades entre cada componente del proyecto. La elección realizada se verá reflejada más adelante en el diagrama de componentes y en el diagrama de despliegue. De esta forma, se podrá evidenciar cómo interactúan las diferentes capas del sistema.

### 4-5. Diagrama de despliegue y de componentes

<img width="1081" height="752" alt="Despliegue" src="https://github.com/user-attachments/assets/2ce4916b-7119-4680-b90e-f9c9cd2b4bb2" />

[Diagrama Componentes y Despliegues.drawio](https://github.com/user-attachments/files/27466645/Diagrama.Componentes.y.Despliegues.drawio)

### 6. Diagrama C4

<img width="2430" height="1312" alt="1" src="https://github.com/user-attachments/assets/b7bbd3f4-430e-48dc-a6c7-6d5736d49e4b" />

<img width="2455" height="491" alt="2" src="https://github.com/user-attachments/assets/35a57a61-c2de-44e2-a88b-90e86ccc05e1" />

<img width="2420" height="848" alt="3" src="https://github.com/user-attachments/assets/e47ede93-f064-4708-bcf0-b8ff6ddd92bb" />

<img width="2434" height="489" alt="4" src="https://github.com/user-attachments/assets/e6f9e0ad-8901-440d-b20c-ba2c469962d3" />

<img width="1246" height="1880" alt="5" src="https://github.com/user-attachments/assets/37c00a9a-1cbd-407c-bf32-0b32cd5db4c0" />

<img width="2350" height="472" alt="6" src="https://github.com/user-attachments/assets/97083fe4-10eb-4953-8882-dae527a96fa2" />

<img width="2415" height="1421" alt="7" src="https://github.com/user-attachments/assets/ddd05242-6133-4c2c-8769-611a111787ad" />

<img width="2350" height="940" alt="8" src="https://github.com/user-attachments/assets/87181edf-32d7-4d18-adbc-18449c854706" />

<img width="2354" height="1377" alt="9" src="https://github.com/user-attachments/assets/599ab139-b3a7-4a08-80c6-19564468e068" />

<img width="2350" height="940" alt="10" src="https://github.com/user-attachments/assets/8567ae8e-a44f-418d-abbf-afd5b99989a0" />

<img width="2411" height="1557" alt="11" src="https://github.com/user-attachments/assets/b967dece-e90b-42c2-8f44-7ca6e06778e2" />

<img width="2350" height="940" alt="12" src="https://github.com/user-attachments/assets/2b30018b-bd8d-471a-896e-c9bc0c5e5f60" />

<img width="2351" height="1698" alt="13" src="https://github.com/user-attachments/assets/f6c56bf0-c2ce-4148-858f-cadd9bddc30c" />

<img width="2350" height="940" alt="14" src="https://github.com/user-attachments/assets/442bd9fc-f8ad-4f05-aad3-0e2710409b94" />

### 7. Aplicación de principios SOLID

## SRP: Single Responsibility Principle

<img width="1267" height="703" alt="SRP1" src="https://github.com/user-attachments/assets/91d5bafb-60cb-40f0-8236-77b88b4950eb" />

El Controller cumple el principio de responsabilidad única porque su única función es manejar la comunicación HTTP entre el cliente y el sistema. Se encarga de recibir las peticiones, transformar el JSON en objetos DTO y delegar la lógica al servicio correspondiente. No contiene reglas de negocio ni accede directamente a la base de datos. Esto permite que cualquier cambio en la lógica interna no afecte al Controller. Gracias a esto, el código es más limpio, organizado y fácil de mantener.

<img width="1259" height="838" alt="SRP2" src="https://github.com/user-attachments/assets/167bc2b4-a9ef-43ba-8866-d25a810902bb" />

El Service cumple SRP porque es la única capa donde se concentra la lógica del negocio del sistema. Aquí se definen las reglas como validar el saldo, registrar ingresos o gastos y actualizar el presupuesto. No se encarga de recibir peticiones HTTP ni de mapear directamente la base de datos. Esto permite que toda la lógica esté centralizada y sea más fácil de modificar o escalar. Además, facilita las pruebas y evita duplicación de código en otras capas.

<img width="1254" height="495" alt="SRP3" src="https://github.com/user-attachments/assets/b71ebb29-1646-4bdd-838c-6f69b900c903" />

El Repository cumple con este principio porque su única responsabilidad es el acceso a los datos. Se encarga de interactuar con la base de datos mediante métodos como guardar, buscar o eliminar registros. No contiene lógica del negocio ni valida reglas del sistema. Esto permite separar completamente la persistencia de la lógica, haciendo el sistema más modular. También facilita cambiar la base de datos en el futuro sin afectar otras capas.

<img width="1229" height="525" alt="SRP4" src="https://github.com/user-attachments/assets/f3066e6e-89c4-4d57-81e0-401a33b308ce" />

El DTO cumple SRP porque su única función es transportar datos entre el cliente y el servidor. No contiene lógica de negocio, ni acceso a base de datos, ni validaciones complejas. Sirve como una estructura simple para recibir o enviar información. Esto evita exponer directamente las entidades y mejora la seguridad del sistema. Además, permite controlar exactamente qué datos se envían o reciben.

## OCP: Open/Closed Principle

<img width="1260" height="614" alt="OCP1" src="https://github.com/user-attachments/assets/35451a0f-c657-4ef9-b19a-07b0a02994d4" />

<img width="1104" height="131" alt="OCP1 1" src="https://github.com/user-attachments/assets/a2dd1704-09b9-4140-9e04-738286398b0c" />

<img width="1197" height="132" alt="OCP1 2" src="https://github.com/user-attachments/assets/b5633257-ef34-48ae-8537-c945d8d61250" />


El principio de abierto/cerrado se aplica en las entidades mediante el uso de herencia. La clase base MovimientoEntity permite extender el sistema creando nuevas clases como IngresoEntity y GastoEntity sin modificar el código existente. Esto hace que el sistema esté abierto a extensiones pero cerrado a modificaciones. Por ejemplo, podrías agregar un nuevo tipo de movimiento sin tocar el Service. Esto reduce el riesgo de errores y mejora la escalabilidad del sistema.

## LSP: Liskov Substitution Principle

<img width="436" height="30" alt="LSP1 1" src="https://github.com/user-attachments/assets/1a118211-880d-4333-951f-489404bbfab3" />

<img width="331" height="28" alt="LSP1 2" src="https://github.com/user-attachments/assets/9c9a53d7-06f3-4589-a4f8-9bd3349a72fc" />

El principio de sustitución de Liskov se cumple porque las clases hijas como IngresoEntity y GastoEntity pueden ser utilizadas en lugar de su clase base MovimientoEntity sin alterar el comportamiento del sistema. Esto se evidencia cuando ambas se guardan usando el mismo repositorio. El sistema no necesita saber qué tipo específico es, ya que funcionan de manera compatible. Esto garantiza coherencia en la jerarquía de clases. Además, facilita la reutilización del código.

## ISP: Interface Segregation Principle

<img width="822" height="433" alt="ISP1" src="https://github.com/user-attachments/assets/e9c20d24-e020-4ec5-bb9a-7e2c592889cd" />

El principio de segregación de interfaces se refleja en el diseño del DTO, ya que solo contiene los atributos estrictamente necesarios (valor y categoriaId). No se incluyen campos innecesarios que compliquen su uso. Esto permite que el DTO sea simple, claro y fácil de manejar. Evita que otras capas dependan de datos que no necesitan. En consecuencia, se mejora la mantenibilidad y se reduce el acoplamiento.

<img width="1124" height="151" alt="ISP1 1" src="https://github.com/user-attachments/assets/ea65b491-33cd-432d-a7be-fa1693e16f5e" />

<img width="1081" height="129" alt="ISP1 2" src="https://github.com/user-attachments/assets/ec5c6c39-3440-4bf5-978d-0098d84c1382" />

<img width="884" height="132" alt="ISP1 3" src="https://github.com/user-attachments/assets/73c622c2-eef0-4af4-9762-0b33b3e7bc10" />

También se aplica ISP en los repositorios, ya que cada uno está enfocado en una entidad específica, como movimientos, categorías o presupuesto. No existe una interfaz grande que maneje todo el sistema. Esto hace que cada repositorio sea más claro y fácil de usar. Además, evita que una clase tenga dependencias innecesarias. Este enfoque mejora la modularidad del sistema y facilita futuras modificaciones.

## DIP: Dependency Inversion Principle

<img width="681" height="253" alt="DIP1" src="https://github.com/user-attachments/assets/3141725c-c769-4c75-9d46-5ddb24625d69" />

El principio de inversión de dependencias se cumple en el Service, ya que este depende de abstracciones (interfaces de repositorio) y no de implementaciones concretas. Spring se encarga de inyectar las dependencias automáticamente. Esto reduce el acoplamiento entre clases y permite cambiar la implementación sin afectar el resto del sistema. Además, facilita la realización de pruebas unitarias. Gracias a esto, el diseño es más flexible y mantenible.




 
