# Chat de atención con Amazon Connect y Amazon Lex V2

Solución de atención al cliente por chat para una empresa ficticia, **Conecta Company**: un sitio web estático en Amazon S3 con un widget de chat, un bot conversacional en español latinoamericano (Amazon Lex V2) y un flujo de contacto (Amazon Connect) que entiende lo que escribe el cliente, lo guía por menús y submenús y lo transfiere a un agente humano.

Este repositorio documenta **mi experiencia práctica** a lo largo del trayecto formativo que realice.

## Contenido

1. [Qué hace la solución](#qué-hace-la-solución)
2. [Arquitectura](#arquitectura)
3. [Servicios utilizados](#servicios-utilizados)
4. [Lo que hice en cada módulo](#lo-que-hice-en-cada-módulo)
5. [Diseño del flujo de contacto](#diseño-del-flujo-de-contacto)
6. [El bot de Lex V2](#el-bot-de-lex-v2)
7. [Problemas encontrados y aprendizaje](#problemas-encontrados-y-aprendizaje)
8. [Cómo replicarlo](#cómo-replicarlo)
9. [Pruebas](#pruebas)
10. [Costos y limpieza](#costos-y-limpieza)
11. [Seguridad: qué no subir al repositorio](#seguridad-qué-no-subir-al-repositorio)
12. [Estructura del repositorio](#estructura-del-repositorio)
13. [Mejoras futuras](#mejoras-futuras)
15. [Créditos](#créditos)

## Qué hace la solución

1. El cliente entra al sitio web y abre el widget de chat.
2. Recibe una bienvenida y escribe lo que necesita **con sus propias palabras**.
3. Amazon Lex V2 identifica la intención y el flujo decide el siguiente paso.
4. Seis áreas de atención: **Inscripciones, Cursos y capacitaciones, Soporte técnico, Información financiera, Equipo comercial y Hablar con un agente**.
5. Inscripciones y Cursos y capacitaciones abren un **segundo nivel** con dos opciones cada uno. Las demás áreas van directo a un agente.
6. Si el bot no entiende, el flujo vuelve a preguntar mostrando las opciones disponibles, con un máximo de **dos intentos**. Si el cliente no responde en **un minuto**, el chat se cierra con un mensaje.
7. Cuando corresponde, el chat transfiere a una cola y lo atiende un agente desde el panel CCP.

## Demo

[![Demo de la solución funcionando](https://img.youtube.com/vi/2aSM9VqU410/maxresdefault.jpg)](https://www.youtube.com/watch?v=2aSM9VqU410)


## Arquitectura

![Arquitectura de la solución](docs/images/arquitectura.png)

Recorrido de una conversación:

| Paso | Qué ocurre |
|---|---|
| 1 | El navegador del cliente carga el sitio estático alojado en Amazon S3. |
| 2 | El snippet del Communication Widget permite iniciar un chat. |
| 3 | El chat entra al Contact Flow publicado en la instancia de Amazon Connect. |
| 4 | El flujo envía el texto del cliente a Amazon Lex V2, que devuelve el nombre de una intent. |
| 5 | Según el intent, el flujo responde, abre un submenú o transfiere a la cola. |
| 6 | La cola está en el routing profile del agente (en este caso Chat) y el agente recibe el chat en el CCP. |

El diagrama en formato vectorial está en [`docs/images/arquitectura.svg`](docs/images/arquitectura.svg).

## Servicios utilizados

### Servicios de AWS

| Servicio | Para qué se usó |
|---|---|
| **Amazon S3** | Hosting del sitio estático (bucket dedicado con website hosting y política de lectura pública). Además, un bucket **privado** para los datos de Connect. |
| **Amazon Connect** | Centro de contacto: instancia, usuarios, colas, flujos y canal de chat. |
| **Amazon Lex V2** | Bot conversacional en español LATAM (`es_419`) que clasifica la intención del cliente. |
| **Amazon CloudWatch Logs** | Logs del flujo de contacto, usado para revisar cualquier error. |

### Funciones de Amazon Connect

| Función | Uso en el proyecto |
|---|---|
| Instancia con *Store users within Amazon Connect* | Administración de usuarios sin SSO. |
| Usuarios, security profiles y routing profiles | Un administrador y un agente de prueba (perfil de seguridad *Agent*, *Basic Routing Profile*). |
| Colas (*BasicQueue*) | Destino de las transferencias, con el canal Chat habilitado en el routing profile. |
| Communication Widget | Chat embebido en el sitio web, restringido al dominio exacto del sitio. |
| Contact Flows | Lógica de la conversación (ver [diseño del flujo](#diseño-del-flujo-de-contacto)). |
| Integración con Lex V2 | El bot se asocia a la instancia y se invoca con el bloque *Get customer input*. |
| Contact Control Panel (CCP) | Interfaz del agente para recibir y atender los chats. |
| Métricas históricas y Contact search | Análisis de los contactos de prueba. |
| Flow logging | Registro de cada bloque ejecutado en CloudWatch Logs. |

## Lo que hice en cada módulo

### Módulo 1: sitio estático en S3

**Qué hice**
- Creé un archivo `index.html` con la estructura de un sitio web basico y `styles.css`.
- Creé un bucket dedicado, activé *Static website hosting* con `index.html` como documento de índice y desactivé *Block Public Access* **solo en ese bucket**.
- Agregué una bucket policy que permite únicamente `s3:GetObject` sobre los objetos del bucket.
- Verifiqué el sitio desde el *website endpoint*.

**Decisiones**
- **Bucket exclusivo para los archivos públicos**, sin ninguna credencial ni dato de clientes. Los datos de Connect van en otro bucket privado.
- **Primero el sitio y después Connect**: el widget exige el dominio del sitio.
- El endpoint de sitio web de S3 usa **HTTP**, no HTTPS. No recomendable en producción.

### Módulo 2: instancia de Connect y Communication Widget

**Qué hice**
- Creé la instancia con identidad administrada dentro de Connect y un usuario administrador.
- Dejé la telefonía fuera de alcance: el proyecto es solo chat.
- Creé el usuario agente con el security profile *Agent* y el *Basic Routing Profile*, y comprobé que el routing profile tuviera **Chat habilitado** y la cola correcta.
- Creé el Communication Widget con el **dominio exacto** del sitio S3, copié el snippet y lo pegué en `index.html`.
- Probé el acceso del agente al CCP en una ventana privada del navegador.

**Decisiones**
- Seguridad adicional del widget (JWT) en **No**: requeriría un servidor que emita tokens, y esta arquitectura es solo estática.
- Sesión del agente en otra ventana del navegador para poder probar como cliente y como agente a la vez.

### Módulo 3: bot de Lex V2 y Contact Flow

Detalle en [Diseño del flujo](#diseño-del-flujo-de-contacto) y [El bot de Lex V2](#el-bot-de-lex-v2).

**Qué hice**
- Creé un bot con idioma español `es_419` con 10 intents (6 de menú principal y 4 de submenús) y sus utterances.
- Hice *Build*, creé una **versión** y un **alias** que apunta a ella, y asocié el bot a la instancia de Connect.
- Construí el Contact Flow y lo asocié al widget.
- Definí el comportamiento de timeout, reintentos y errores.

### Módulo 4: pruebas, métricas y entrega

**Qué hice**
- Probé conversaciones por rutas distintas con el agente en estado *Available* en el CCP.
- Consulté las métricas históricas (contactos atendidos, tiempo promedio de atención, contactos en cola).
- Usé Contact search para localizar los contactos y revisar cola, agente y duración.


## Diseño del flujo de contacto

El flujo final tiene **26 bloques de 8 tipos**. Basicamente: **Lex entiende y el flujo enruta**. El flujo no analiza texto; compara el nombre del intent que devuelve Lex con sus condiciones.

```mermaid
flowchart TD
    A["Inicio: logging, cola de trabajo e idioma es-419"] --> B{"Lex nivel 1: menú principal"}
    B -->|SoporteTecnico| M1["Mensaje de soporte"] --> T["Transferir a cola"]
    B -->|InformacionFinanciera| M2["Mensaje de finanzas"] --> T
    B -->|EquipoComercial| M3["Mensaje comercial"] --> T
    B -->|HablarConAgente| M4["Mensaje de agente"] --> T
    B -->|Inscripciones| C{"Lex nivel 2A"}
    B -->|CursosCapacitaciones| D{"Lex nivel 2B"}
    C -->|CursosDisponibles| R1["Respuesta"] --> T
    C -->|ProcesoInscripcion| R2["Respuesta"] --> T
    D -->|DuracionContenido| R3["Respuesta"] --> T
    D -->|CertificadosFinalizacion| R4["Respuesta"] --> T
    B -->|no reconocido| L{"Loop: 2 reintentos"}
    L -->|continuar| Q["Mensaje con las opciones"] --> B
    L -->|agotados| X["Aviso"] --> T
    B -->|timeout 60 s| Z["Mensaje de cierre"] --> F["Desconectar"]
    B -->|error| E["Mensaje de inconveniente"] --> T
    T -->|cola llena| W["Aviso"] --> F
    T --> F
```

Cada submenú (2A y 2B) tiene además su propio Loop de reintentos y su propia salida de timeout y error, que no se dibujaron para mantener el diagrama legible.

### Bloques utilizados y por qué

| Bloque | Cant. | Función | Por qué se eligió |
|---|---|---|---|
| Set logging behavior | 1 | Activa el registro del flujo en CloudWatch | Permitió ver qué intent devolvía Lex y detectar los problemas de clasificación. |
| Set working queue | 1 | Define la cola de destino | Se fija al inicio para que cualquier ruta, incluso la de error, pueda transferir. |
| Bloque de idioma | 1 | Fija el idioma del contacto en `es-419` | Connect lo usa para invocar al bot en el idioma correcto.
| Get customer input (Lex V2) | 3 | Pregunta, envía la respuesta a Lex y recibe el intent | Cumple el requisito de lenguaje natural. Hay un bloque por nivel porque cada uno tiene su pregunta y sus intents válidas. |
| Loop | 3 | Limita los reintentos a 2 | Evita bucles infinitos. |
| Send message | 15 | Envía texto al cliente | En chat el cliente siempre debe saber qué sucede: reintentos, avisos antes de transferir, errores y cierre. |
| Transfer to queue | 1 | Pasa el chat a la cola | Un solo punto de transferencia para todas las rutas; el manejo de cola llena queda en un único lugar. |
| Disconnect | 1 | Termina el chat | Todas las rutas terminan de forma explícita. |

### Manejo de excepciones

| Situación | Salida del bloque | Decisión |
|---|---|---|
| El cliente no responde en 60 s | `InputTimeLimitExceeded` | Mensaje de cierre y desconexión. No se transfiere: un cliente ausente no debe ocupar un agente. |
| Lex no reconoce la solicitud | `NoMatchingCondition` | Loop de 2 repeticiones. Cada repregunta muestra las opciones disponibles. Al agotarse, se avisa y se transfiere. |
| Error inesperado | `NoMatchingError` | Mensaje de inconveniente y transferencia a un agente. |
| Cola llena | `QueueAtCapacity` | Aviso y desconexión. |

### Decisiones de diseño

- **Mensajes personalizados por área.** Cada opción directa tiene su propio mensaje antes de transferir (soporte, finanzas, comercial y agente) y todas convergen en el mismo bloque de transferencia.
- **Atajos para las intents de segundo nivel.** El menú principal también acepta `CursosDisponibles`, `ProcesoInscripcion`, `DuracionContenido` y `CertificadosFinalizacion`. Si el cliente es específico desde el primer mensaje, se le responde sin obligarlo a pasar por el submenú.
- **Un solo Transfer y un solo Disconnect.** Menos bloques repetidos y errores manejados en un único sitio.
- **Reintentos independientes por nivel.** Cada nivel cuenta sus propios fallos.

## El bot de Lex V2

- **Idioma:** Spanish (Latin America), `es_419`.
- **Intents del menú principal:** `Inscripciones`, `CursosCapacitaciones`, `SoporteTecnico`, `InformacionFinanciera`, `EquipoComercial`, `HablarConAgente`.
- **Intents de submenú:** `CursosDisponibles`, `ProcesoInscripcion` (de Inscripciones) y `DuracionContenido`, `CertificadosFinalizacion` (de Cursos y capacitaciones).
- **Versión y alias:** Connect invoca un **alias** que apunta a una **versión** del bot, no al borrador.

## Problemas encontrados y aprendizaje

| Problema | Causa | Solución |
|---|---|---|
| El bot no reconocía frases que sí funcionaban en el panel de pruebas de Lex | Connect usaba un alias apuntando a una **versión anterior**. El panel *Test* con Draft no refleja lo que ve Connect. | Después de cada cambio: Build, crear versión nueva, apuntar el alias a ella y probar en un chat **nuevo**. |
| "Qué cursos tienen" iba a la intent equivocada | `CursosCapacitaciones` y `CursosDisponibles` tenían frases muy parecidas. | Frases generales en la primera y términos específicos ("disponibles", "catálogo") en la segunda. Más variantes por intent. |
| Palabras sin sentido ("tenis", "que tal") se clasificaban como intents válidas | El umbral de confianza por defecto era permisivo (0,40) y Lex hacía coincidencias aproximadas. | Medir la confianza en el panel *Inspect → JSON input and output* y subir el umbral por encima de las palabras sin sentido y por debajo de las frases válidas. El cambio se hace en Draft y requiere nueva versión y alias. |
| El flujo no seguía la rama esperada | Los nombres de las intents no coincidían con los de las condiciones del flujo. | Los nombres deben ser exactos. En los logs, Connect muestra la intent con solo la primera letra en mayúscula (por ejemplo `Fallbackintent`), pero la comparación usa el nombre real.
| El chat no llegaba al CCP | Agente en estado Offline o cola ausente del routing profile con Chat habilitado. | Estado *Available* y revisar el routing profile del agente. |

## Cómo replicarlo

### Requisitos previos

- Una cuenta de AWS con permisos para S3, Amazon Connect y Amazon Lex V2.
- Conocer los [costos](#costos-y-limpieza) antes de empezar.
- Connect y Lex deben estar en la **misma región**.

### Paso 1: sitio estático en S3

1. Crear un `index.html` y `styles.css`.
2. Crea un bucket **dedicado**, activar *Static website hosting* con `index.html` como índice y desactivar *Block Public Access* solo en ese bucket.
3. Agrega una bucket policy de solo lectura:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::NOMBRE-DE-TU-BUCKET/*"
       }
     ]
   }
   ```
4. Subir los archivos y anotar el *Bucket website endpoint*.

### Paso 2: instancia de Amazon Connect

1. Crea la instancia con **Store users within Amazon Connect** y un administrador.
2. Crea un usuario agente con el security profile *Agent* y el *Basic Routing Profile*.
3. En el routing profile, habilita **Chat** (concurrencia de al menos 1) y confirmar que `BasicQueue` está incluida.

### Paso 3: bot de Lex V2

1. En Amazon Lex V2 crea un bot con el idioma **Spanish (Latin America)**.
2. Crea las 10 intents y las utterances.
3. Hacer **Build**, probar en el panel *Test* y revisar las puntuaciones en *Inspect*.
4. Crea una **versión** del bot y un **alias** que apunte a la version, con `es_419` habilitado.
5. En la consola de Connect, abrir la instancia, ir a **Flows → Amazon Lex** y asocia el bot.


### Paso 4: widget de chat

1. En **Channels → Communication widgets** crear un widget con el dominio exacto del sitio (`http://...`), el chat habilitado y un flujo.
2. Copiar el snippet, pegarlo en `index.html` antes de `</body>`.
3. Abrir el sitio y comprobar que aparece el botón de chat.

### Paso 5: prueba como cliente y como agente

1. En otra ventana (privada), inicia sesión con el usuario agente, abre el CCP y ponte en **Available**.
2. En el sitio, inicia un chat y recorre las rutas de la sección siguiente.


Para depurar, consulta en CloudWatch Logs el campo `Results` del bloque `GetUserInput`: muestra la intent que devolvió Lex.

## Costos y limpieza

Revisar los precios de Amazon Connect (cobra por uso del canal), Lex V2, S3 y CloudWatch antes de empezar.
- Al terminar, y después de guardar las evidencias:
  1. Desactiva o elimina el widget.
  2. Elimina la instancia de Connect siguiendo la [guía oficial](https://docs.aws.amazon.com/connect/latest/adminguide/delete-connect-instance.html).
  3. Elimina el bot de Lex V2 con sus alias y versiones.
  4. Vacía y elimina el bucket del sitio y revisar los buckets privados creados para Connect.
  5. Revisar los grupos de logs de CloudWatch: eliminar la instancia no garantiza que se borren todos los recursos relacionados.
  6. Consultar Billing y Cost Explorer unos días después.



## Estructura del repositorio

```text
.
├── README.md
├── docs/
   └── images/
       ├── arquitectura.png
       └── arquitectura.svg
```

## Mejoras futuras

- Un intent `Saludo` ("hola", "buenas") que responda con las opciones sin consumir un reintento.
- Un bloque de reintento con texto distinto para no repetir la bienvenida.
- Una cola y un routing profile por área de atención.
- Atributos de sesión y de contacto para mostrar al agente el motivo de la consulta.
- HTTPS delante de S3 y autenticación del widget con tokens firmados en un entorno productivo.
- Infraestructura como código para crear todos los recursos de forma reproducible.

## Créditos

Basado en el desafío [AWS Connect Challenge LATAM](https://github.com/In2clouds-Brazil/aws-connect-challenge-latam) de In2Clouds.
