---
sidebar_position: 2
---

# Primeros pasos

Para comenzar con Meshtastic, necesitarás al menos un dispositivo compatible con LoRa. Aquí tienes algunas opciones populares para principiantes, con precios aproximados (pueden variar según el proveedor, aunque lo más típico es comprar en AliExpress):

### Nodos portátiles

Para llevar encima: excursiones, coche o nodo móvil en general.

| Dispositivo | MCU | Descripción | Precio aproximado | DIY | WiFi |
|-------------|-----|-------------|-------------------|:---:|:----:|
| SenseCAP Mesh Tracker X1 | nRF52840 | Compacto, bajo consumo, con GPS, resistencia al agua (IP66), chip de cuarta generacion LR2021. Ideal para excursionistas y nodo móvil en general. | 60-70 € | ❌ No | ❌ |
| SenseCAP T1000-E | nRF52840 | Version antigua del X1, suele ser un poco mas barato, tiene chip mas antiguo y menos bateria, aunque sigue siendo un clasico. | 40-50 € | ❌ No | ❌ |
| Seeed Wio Tracker L1 Pro | nRF52840 | Con pantalla OLED de 1,3", joystick, GPS y batería de 2000 mAh. | 45-55 € | ❌ No | ❌ |
| Heltec MeshPocket V2 | nRF52840 | Batería externa de 10.000 mAh para el móvil (Qi2) con nodo, pantalla a color y GPS. | 90-100 € | ❌ No | ❌ |
| LILYGO T-Deck / T-Deck Plus | ESP32-S3 | Similar a una BlackBerry, con teclado y pantalla (el Plus incluye GPS y batería).<br/>⚠️No recomendado como primer dispositivo. | 70–90 € | ❌ No | ✅ |
| Heltec T114 | nRF52840 | Placa de bajo consumo; añade batería y carcasa a tu gusto. | 30-45 € | 🧩 Kit | ❌ |
| Seeed Xiao nRF52 + Wio-SX1262 | nRF52840 | Muy pequeño, para un nodo de bolsillo a tu medida (batería y carcasa aparte). | 15-25 € | 🔧 Sí | ❌ |
| FakeTec portátil | nRF52840 | Placa ProMicro más módulo LoRa, con batería y carcasa impresa en 3D. | 20–50 € | 🔧 Sí | ❌ |

### Nodos fijos (solares o enchufados)

Para dejar instalados en casa, en una ventana, en el tejado o en el monte.

| Dispositivo | MCU | Descripción | Alimentación | Precio aproximado | DIY | WiFi |
|-------------|-----|-------------|:------------:|-------------------|:---:|:----:|
| RAK 3401 1W | nRF52840 | Muy bajo consumo, ideal para nodos solares que no requieran soldar | ☀️ Solar | 60 € | 🧩 Kit | ❌ |
| Seed Xiao nRF52 | nRF52840 | Compacto, bajo consumo. | ☀️ Solar | 20 € | 🔧 Sí | ❌ |
| Opciones DIY (como la «FakeTec») | ESP32 / nRF52** | Puedes construir tu propio dispositivo con un chip de bajo consumo, ideal para nodos solares. | ☀️ Solar | 20–50 € | 🔧 Sí | 🤷** |
| Heltec V4.3 | ESP32-S3 | Versión más moderna del V3 con amplificador de potencia y LNA configurable. | 🔌 Enchufado | 30-40 € | 🧩 Kit | ✅ |
| Seed Xiao ESP32-S3 | ESP32-S3 | Compacto, con WiFi. | 🔌 Enchufado | 20 € | 🔧 Sí | ✅ |

🤷** En las opciones DIY (hazlo tu mismo), depende del chip que compres. Si usas un ESP32, tendrá WiFi. Si optas por un nRF52 para ahorro de batería, no lo tendrá.

**Recomendación**:
* **Portátiles:** el X1 y el T1000E son excelentes por su facilidad de uso y precio.
* **Fijos solares:** mejor con nRF52 por su bajo consumo.
* **Fijos enchufados:** un ESP32-S3 es buena opción si quieres WiFi.
* **DIY:** dentro de lo posible recomendamos opciones con chips LR2021, o en su defecto Ebyte E22P-868M30S.
* No compres radios con SX1276, y revisa la frecuencia usamos 868 MHz. Algunos nodos venden versiones especificas para 433MHz o 915MHz que no sirven para nuestra malla.
* Compra al menos dos dispositivos para probar la comunicación, ya que Meshtastic requiere múltiples nodos.

### ¿Qué significa DIY?

**DIY** son las siglas de *Do It Yourself* («hazlo tú mismo»): en lugar de comprar un aparato terminado, lo montas tú juntando una placa, la radio LoRa, la antena, la batería y la carcasa. En las tablas verás:

- ❌ **No:** viene montado, listo para flashear o usar.
- 🧩 **Kit:** piezas que encajan o se conectan, normalmente sin soldar. La batería o la carcasa pueden ir aparte.
- 🔧 **Sí:** lo montas tú y es posible que tengas que soldar.

¡Y hay muchísimo para montárselo uno mismo! Placas (PCBs) como la FakeTec, las Albatastic o las Seeed Xiao (que necesitan un módulo LoRa aparte), módulos de radio, carcasas para imprimir en 3D, kits solares… Suele salir más barato, puedes adaptarlo justo a lo que necesitas y se aprende mucho. Si te animas, pregunta en la comunidad.

:::danger
**Potencia máxima legal en 868 MHz**

En España, en la banda 869,4–869,65 MHz (la que usa nuestra malla) el límite es de **500 mW p.r.a. (27 dBm)**, con un ciclo de trabajo máximo del 10 %. La p.r.a. **incluye la antena**, no solo la potencia del equipo:

`potencia del equipo (dBm) + ganancia de la antena (dBi) − 2,15 − pérdidas de cable (dB) ≤ 27`

Por ejemplo, sin contar pérdidas, con una antena de 5 dBi el equipo no debe emitir más de unos 24 dBm.

Ojo con los equipos con amplificador (Heltec V4.3, RAK 3401 1W y algunos módulos DIY): pueden superar el límite, y la potencia que ajustas puede no coincidir con la que realmente sale. Compruébalo antes de dejar el nodo funcionando.
:::

### Hardware antiguo o no recomendado

Estos dispositivos ya no están en nuestra lista principal. Si ya tienes uno, en general puedes seguir usándolo, pero para una compra nueva hay opciones mejores.

| Dispositivo | MCU | Por qué no lo recomendamos | Alternativa |
|-------------|-----|----------------------------|-------------|
| Heltec V3 | ESP32-S3 | Generación anterior, sustituida por el V4.3. Consume bastante más que un nodo nRF52. | Heltec V4.3 |
| Heltec V4 (anterior al V4.3) | ESP32-S3 | El LNA no es configurable como en el V4.3 y necesita filtro. | Heltec V4.3 |
| LILYGO T-Beam clásico | ESP32 | Monta el chip de radio SX1276, antiguo y con peor rendimiento. | SenseCAP X1 o T1000-E |
| LILYGO T-Beam Supreme | ESP32-S3 | Más voluminoso y con más consumo que los trackers con nRF52. | SenseCAP X1 o T1000-E |
| LILYGO T-Echo | nRF52840 | Por precio, hay opciones con GPS más interesantes, como el X1 con chip LR2021. | SenseCAP X1 |
| RAK WisBlock (RAK4631) | nRF52840 | No está obsoleto, pero para nodos solares sin soldar preferimos el kit de 1 W. | RAK 3401 1W |

**Dónde comprar**: Puedes adquirir dispositivos en sitios como AliExpress o Amazon.

:::warning
Asegúrate de que el dispositivo que compras sea compatible con la frecuencia LoRa de tu región (868 MHz en Europa). Consulta las frecuencias regionales en la documentación oficial.
:::

## Accesorios

- **Antena adecuada**: ⚠️<u>No recomendamos la antenas de serie.</u>⚠️<br/>
[Pulsa aquí para ver las antenas recomendadas.](/docs/guias-basicas/antenas) <br/>
Verifica que la antena sea compatible con la frecuencia de tu dispositivo (por ejemplo, 868 MHz para Europa). Algunos dispositivos, como el T-Beam, pueden incluir una antena de 433 MHz que no es óptima para 868 MHz.
- **Filtro**: Se conectan entre el nodo y la antena y sirven para reducir el ruido provocado por antenas cercanas como por ejemplo antenas de telefonía.
- **Batería**: Muchos dispositivos requieren baterías recargables (como celdas 18650 para el T-Beam). Suelen costar 5-10 euros.
- **Carcasa**: Puedes usar carcasas impresas en 3D para proteger los dispositivos. Hay diseños gratuitos en línea o puedes comprarlas en sitios como Etsy o eBay.

## Software

- **Navegador**: Necesitarás Google Chrome, Edge o basado en Chromium para usar el flasher de Meshtastic, ya que no es compatible con Firefox.
- **Aplicación móvil**: Descarga la app de Meshtastic para iOS o Android para configurar y gestionar tus dispositivos desde tu teléfono.
- **Controladores**: Dependiendo del dispositivo, podrías necesitar controladores del puerto serie (como para ESP32 o nRF52/RP2040). Consulta las instrucciones en la documentación oficial.

:::tip
Si estás un poco perdido con tanta información o acabas de llegar te recomendamos este video de EA3GRN:
<div style={{ position: "relative", paddingBottom: "56.25%", height: 0, overflow: "hidden" }}>
  <iframe
    src="https://www.youtube.com/embed/qi3clr-u6-4?si=ptsZYemF3QCxuFoa"
    title="YouTube video player"
    frameBorder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerPolicy="strict-origin-when-cross-origin"
    allowFullScreen
    style={{ position: "absolute", top: 0, left: 0, width: "100%", height: "100%" }}
  />
</div>
:::

## Flashear el firmware de Meshtastic

:::danger
**¡Importante! ¡Conecta la antena lo primero!**: Conecta **siempre** la antena al dispositivo **antes de encenderlo** para evitar dañar el módulo LoRa.
:::

El primer paso para usar tu dispositivo es instalar el firmware de Meshtastic. Sigue estos pasos:

1. **Accede al flasher web**: Visita [Meshtastic Web Flasher](https://flasher.meshtastic.org/) usando Chrome o Edge.
2. **Selecciona tu dispositivo y elige la versión de firmware**: Recomendamos la última versión «Stable».
3. **Flashea el firmware**:
   - Conecta el dispositivo a tu computadora mediante USB.
   - Sigue las instrucciones del flasher. En algunos casos, el firmware se escribe directamente por puerto serie; en otros, descargarás un archivo UF2 que deberás arrastrar al dispositivo (aparecerá como un dispositivo de almacenamiento USB).
4. **Verifica**:
   - Una vez flasheado, el dispositivo se reiniciará y estará ejecutando Meshtastic. No te preocupes, flashear no elimina configuraciones personalizadas como el nombre o la región, a menos que elijas borrar todos los datos.

:::tip
Hay disponible una guía más extensa sobre cómo flashear tu dispositivo. Si te está costando la tienes disponible aquí: [Guia Flasheo de Firmware](guias-basicas/flashear-firmware.md)
:::

:::note
Si tienes problemas, revisa los controladores del puerto serie o consulta la documentación oficial de tu dispositivo específico.
:::

## Configurar tu dispositivo

Una vez que el firmware está instalado, configura tu dispositivo para unirlo a la red en malla:

1. **Conecta el dispositivo**:

   - **Por Bluetooth**: Usa la app de Meshtastic en tu teléfono o el cliente web en [client.meshtastic.org](https://client.meshtastic.org). Introduce el PIN que aparece en la pantalla OLED del dispositivo para emparejarlo. (Si no tiene pantalla, el PIN predeterminado es 123456).
   - **Por USB/Serial**: Conecta el dispositivo a tu ordenador y usa el cliente web.
   - **WiFi (en algunos dispositivos)**: Algunos nodos, como el T-Deck, permiten configuración por WiFi.

2. **Configura los ajustes básicos**:

   - **Región**: Selecciona tu región (por ejemplo, «Europa» para 868 MHz o «EE.UU.» para 915 MHz). Esto es obligatorio para cumplir con las regulaciones de frecuencia.
   - **Nombre del nodo**: Asigna un nombre único a tu dispositivo para identificarlo en la red (por ejemplo, «Nodo de Juan»).
   - **Canal**: Por defecto, los dispositivos usan un canal público. Puedes crear canales privados con cifrado para comunicarte solo con tu grupo. Comparte la clave de cifrado mediante un código QR o texto. El QR que usamos en España lo puedes encontrar en Telegram: [@meshtastic_esp](https://t.me/meshtastic_esp).
   - **Preset de LoRa**: Aunque el ajuste que viene predeterminado es «Long_Fast», la mayoría de personas prefieren un ajuste personalizado (desmarcando _Usar predefinido_) debido a que tiene mejor rendimiento. Este ajuste no está en el desplegable de presets porque es de la comunidad y hay que configurarlo, se llama SFNarrow. Revisa qué configuración se utiliza en tu zona ya que solo podrás comunicarte con nodos que usen el mismo preset.

3. **Prueba la conexión**:
   - Enciende al menos dos dispositivos y verifica que se detecten mutuamente en la red. Envía un mensaje de prueba desde la app o el cliente web, como «¡Hola, estoy probando!».

## Consejos para principiantes

:::danger
**No enciendas NUNCA el dispositivo sin antena conectada**

Si la energía de la radio no tiene "por donde salir", rebotará y te quemará la radio dejando el módulo inservible.
:::

:::warning
**No cambies configuraciones sin entenderlas**

Si lo haces, **empeorarás el rendimiento de la red para todos.** Las principales opciones que **perjudican** a la malla, y que por tanto debes **EVITAR**:

- **Configurar más de 3-4 saltos (hops).** No son necesarios y provocan bucles en las rutas.
- **Usar el modo Router sin planificarlo antes con la comunidad.** Ante la duda utiliza CLIENT o CLIENT_MUTE.
- **Reducir los intervalos de telemetría.** Es la mayor fuente de tráfico innecesario que satura la malla.
- **Usar el modo RangeTest.** Molesta a los demás y satura enormemente la red.
  :::

:::tip
Revisa nuestra guía de [buenas prácticas](buenas-practicas.md) para asegurarte de que tienes una configuración que no va a perjudicar al resto de la red.
:::

1. **Prueba con dispositivos simples primero**:

   - **Empieza fácil**: Usa un Heltec V3 conectado a tu teléfono.
   - **Evita complicaciones**: No compres dispositivos avanzados como el T-Deck o los RAK hasta que entiendas lo básico.

2. **No te preocupes si no ves otros nodos al principio**:

   - **Saca tu nodo por la ventana**: (Acércalo al menos). Meshtastic funciona muy mal dentro de los edificios.
   - **Pregunta a la comunidad sobre tu antena**: La antena que utilices marca totalmente la diferencia y puede doblar tu alcance.
   - **Consejo**: Prueba de cerca con dos dispositivos para asegurarte de que todo funciona bien primero.

3. **Experimenta poco a poco**:

   - Una vez que configures tus dispositivos, prueba diferentes configuraciones, como ajustar la potencia de transmisión o probar nodos en exteriores para maximizar el alcance.
   - Pero hazlo con cuidado para no romper nada.

4. **Busca ayuda si algo no funciona**:

   - **Meshtastic tiene una comunidad muy útil**:
     - **Pregunta**: Hay un canal de Telegram en España ([@meshtastic_esp](https://t.me/meshtastic_esp)) donde puedes resolver tus dudas. También está el subreddit [r/meshtastic](https://www.reddit.com/r/meshtastic/).
     - **Revisa la documentación oficial**: [Meshtastic.org](https://meshtastic.org) tiene guías fáciles de entender.

5. **MQTT es solo para analizar la malla, no para enviar mensajes**:

   - **MQTT es una herramienta que reporta datos de nuestros nodos por internet.** En España no se utiliza para transportar mensajes, todas las comunicaciones van por la malla de radio porque eso es lo interesante de Meshtastic. [Info MQTT](preguntas-frecuentes#mqtt-downlink)
   - **Lo utilizamos principalmente para observar la red**. Hay herramientas como el [Mapa](https://mapa.meshtastic.es) o [Meshview](https://meshview.meshtastic.es) que sirven para ver en tiempo real, a través de internet el estado de la red de Meshtastic en España.
   
   - **Asegurate de tener activo "OK to MQTT" o "Permitir MQTT"** en los ajustes LoRa para aparecer en estas herramientas. Te va a ser de gran utilidad para realizar comprobaciones. [Mas info](mapas#como-aparecer-en-mapas)

6. **Advertencia para radioaficionados: No actives el modo HAM**:

   - **Si eres radioaficionado y tienes una licencia HAM**, podrías querer activar el «modo HAM» en Meshtastic para usar funciones avanzadas. Pero no lo hagas por estos motivos:
     - **Las comunicaciones HAM no pueden ir cifradas**: Por regulaciones de radioaficionados, los mensajes en modo HAM deben ser abiertos y sin cifrado. Esto significa que no podrás comunicarte con nodos que usen canales cifrados, que son los más comunes en Meshtastic.
     - **Puedes violar regulaciones**: Aunque tengas licencia, un uso incorrecto del modo HAM podría incumplir las leyes de tu país sobre frecuencias y potencia.
     - **No es necesario para aprender**: Puedes usar Meshtastic perfectamente en el modo normal sin activar esta función.
   - **Consejo**: Deja el modo HAM desactivado y usa los ajustes predeterminados hasta que tengas más experiencia y entiendas bien las implicaciones legales y técnicas.

7. **No ignores la versión de firmware que utilizas**:
   - **El firmware es el programa que hace funcionar tu dispositivo**. Es importante tener la última versión **estable**:
     - **No utilices la ultimísima versión**, pero tampoco lo dejes sin actualizar nunca. **Recomendamos usar la rama beta.**
     - **Podrías quedarte atrás**: Las actualizaciones arreglan problemas y añaden funciones.
      - **Si tienes algún problema extraño, podría ser culpa de tu versión.**
   - **Consejo**: Revisa si hay actualizaciones en [flasher.meshtastic.org](https://flasher.meshtastic.org).

## Recursos útiles

- Existen canales de YouTube donde aprender mucho sobre Meshtastic. Si estas empezando te recomendamos estos canales: [Quixote Network](https://www.youtube.com/watch?v=97vBRb78pds&list=PL9CwkuZm9m_08d8CFcOcm7wj0NujUWdfn), [EA3GRN](https://www.youtube.com/watch?v=qi3clr-u6-4&list=PLLFrLgZ4YFd3nmCHLAl0wxiAJCvSjeWrb&index=8&ab_channel=ea3grn) o [Caracolmaker](https://www.youtube.com/@caracolmaker/videos)


- Documentación oficial: [Meshtastic.org](https://meshtastic.org)
- Comunidad en Reddit: [r/meshtastic](https://www.reddit.com/r/meshtastic/)
- Comunidad Telegram España: [@meshtastic_esp](https://t.me/meshtastic_esp)

Con esta guía, deberías estar listo para configurar tu primer nodo Meshtastic y explorar las posibilidades de la comunicación sin Internet. ¡Empieza con un par de dispositivos, experimenta poco a poco y únete a la comunidad para seguir aprendiendo!
