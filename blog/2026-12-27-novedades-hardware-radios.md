---
slug: novedades-hardware-radios-2026
title: 📻 Novedades de hardware - Qué radios LoRa usar (y cuáles retirar) en tus nodos solares
authors: []
tags: [Hardware, DIY, Solar, LoRa, PCB]
description: >
  Repasamos el estado actual de los módulos de radio para Meshtastic: por qué el HT-RA62, los SX127X
  y los E22 sin filtrar ya no son buena opción para nodos solares, el papel de transición del E22P y por qué
  apostamos por la nueva generación LR2021 (Ebyte E80 y G-NiceRF LoRa2021). Incluye las PCBs de la
  comunidad compatibles con cada módulo.
---

# Novedades de hardware: es hora de renovar las radios 📻

El ecosistema de módulos LoRa ha cambiado mucho en el último año. Semtech ha lanzado su **cuarta generación de transceptores (LR2021, "LoRa Plus")** y los fabricantes ya tienen módulos listos para montar. Al mismo tiempo, la malla ha crecido, hay más nodos en puntos altos y más ruido de RF alrededor, y eso deja en evidencia las limitaciones de algunas radios que hasta hace poco recomendábamos.

En este artículo te contamos **qué módulos consideramos ya obsoletos para nodos solares, cuáles quedan como opción de transición y cuáles recomendamos a partir de ahora**, junto con las PCBs de la comunidad en las que puedes montarlos.

<!-- truncate -->

---

##  Resumen rápido

### Módulos para DIY

| Estado | Módulo | Chip | Recomendación |
| :--- | :--- | :--- | :--- |
| 🔴 **Obsoleto** | **Módulos SX127X** (RA-01, RA-02, RFM95…) | SX1276 / SX1278 | No usar en nodos solares |
| 🔴 **No recomendado** | **Heltec HT-RA62** | SX1262 | No usar en nodos solares nuevos |
| 🔴 **No recomendado** | **Ebyte E22 sin filtrar** (E22-900M30S, E22-900M22S…) | SX1262 + PA/LNA | No usar sin filtro externo |
| 🟡 **Transición** | **Ebyte E22P** (E22P-868M30S) | SX1262 + PA/LNA + doble filtro SAW | Válido, pero ir reduciendo su uso |
| 🟢 **Recomendado** | **Ebyte E80** (preferiblemente **E80-900M2212S, LR2021**) | LR2021 / LR1121 | Opción preferente |
| 🟢 **Recomendado** | **G-NiceRF LoRa2021** | LR2021 | Opción preferente |

### Módulos comerciales

| Estado | Módulo | Chip | Recomendación |
| :--- | :--- | :--- | :--- |
| 🔴 **No recomendado** | **Heltec V3 y V4** | SX1262 | Mismos problemas del HT-RA62 y mayor consumo |
| 🟡 **Transición** | **RAK 1W (Kit RAK-3401)** | SX1262 + PA/LNA + filtro SAW | Menor consumo que los DIY E22P, aunque mayor precio, recomendable usar con un MPPT distinto del que incorpora. |


---
 
## 🔴 Lo que dejamos de recomendar

### Heltec HT-RA62

El HT-RA62 ha sido durante mucho tiempo la radio "por defecto" de muchas PCBs DIY por su precio y su formato compatible con el RA-01SH. Sin embargo, en un **nodo solar fijo** se queda corto:

* **Sin etapa de recepción (LNA) ni filtrado**: el SX1262 está prácticamente "a pelo" contra la antena. En un tejado o un cerro, donde llegan señales fuertes de otros servicios (telefonía móvil, radioenlaces…), la sensibilidad real cae.
* **Potencia limitada** frente a módulos con PA, lo que reduce margen en los enlaces largos que precisamente justifican un nodo solar.
* Hoy existen alternativas de **nueva generación a precio similar** que mejoran en todos los apartados.

Si ya lo tienes instalado y funciona, no hace falta correr a cambiarlo, pero **no lo recomendamos para nodos nuevos**. Para un nodo de mano o de pruebas sigue siendo perfectamente válido.

### Módulos SX127X (SX1276 / SX1278)

Los SX127X (RA-01, RA-02, RFM95, las placas antiguas tipo T-Beam/TTGO v1…) son la **primera generación** de chips LoRa y deberían considerarse **obsoletos** para cualquier nodo de infraestructura y/o solar:

* **Mayor consumo en recepción** que la familia SX126X y posteriores. En un nodo solar, que pasa el 99 % del tiempo escuchando, esto se traduce directamente en más batería y más panel.
* **Menor sensibilidad** y menor potencia máxima de chip que las generaciones posteriores.
* La mayoría de módulos usan **cristal (XTAL) en lugar de TCXO**. Dentro de una caja al sol, los cambios de temperatura hacen derivar la frecuencia, algo especialmente problemático con **presets de banda estrecha como SFNarrow**, que es el que usamos en la malla.
* **Incompatibilidades con mallas**: Incompatibles con los Spreading Factors (SF) 5 y 6, y en algunos chips tambien son incompatibles con el ancho de banda de 62.5kHz que usamos en SFNarrow.

👉 **No los uses en nodos solares.**

### Ebyte E22 sin filtrar

Los E22 (E22-900M30S, E22-900M22S…) integran PA y LNA, lo cual es bueno… salvo por un detalle: **no llevan filtro SAW** en la entrada. El LNA amplifica todo lo que entra por la antena, incluidas señales fuera de banda muy potentes (por ejemplo, las bandas de telefonía móvil de 800/900 MHz, muy cercanas a 868 MHz).

En un nodo elevado esto provoca:

* **Saturación del receptor ("sordera")**: el nodo deja de escuchar paquetes débiles aunque el RSSI parezca normal.
* **Suelo de ruido alto** y SNR peores de lo esperado.

Si ya tienes un E22 sin filtrar instalado, la solución es añadir un **filtro SAW o de cavidad de 868 MHz** entre la radio y la antena. Para nodos nuevos, **no lo recomendamos**.

---

## 🟡 En transición: Ebyte E22P

El **E22P-868M30S** es la evolución del E22: mantiene PA y LNA y **añade filtrado SAW** en el front-end, lo que resuelve en buena parte los problemas de saturación del E22 clásico. Ha sido nuestra recomendación durante este último año y **sigue siendo una opción perfectamente válida**.

Aun así, recomendamos **ir reduciendo su uso** en favor de la nueva generación:

* Sigue basado en el **SX1262**, un chip de la generación anterior.
* Los módulos LR2021 ofrecen **mejor sensibilidad y menor consumo** a un precio similar, y además abren la puerta a otras bandas y modulaciones.
* Las PCBs más recientes de la comunidad ya soportan E80, así que el cambio es sencillo.

Si tienes E22P en el cajón, úsalos sin problema; si vas a comprar, **mira primero el E80 o el LoRa2021**.

---

## 🟢 Lo que recomendamos: la nueva generación

### G-NiceRF LoRa2021

El **LoRa2021** de G-NiceRF es otro módulo SPI basado en el **LR2021**:

* Cobertura **multibanda**: sub-GHz, 2.4 GHz y banda S.
* Sensibilidad anunciada de hasta **-142 dBm** y consumo en reposo de **~2 µA**.
* Formato compacto: **19,72 × 15 mm**, paso de pines de 1,2 mm.
* Existe también la variante **LoRa2021F33-2G4** de alta potencia (2 W en 433, y 1W en 868), pensada para otros usos (banda 70cm radioaficionados): recuerda que en Europa los límites legales en 868 MHz y 2.4 GHz son muy inferiores, así que **configura siempre la potencia dentro de la normativa**. **Al igual que en los DIY con E22P, el firmware no considera la ganancia del PA por lo que hay que ajustar manualmente.**

:::info Soporte en firmware
El LR2021 es un chip muy reciente. RadioLib ya lo soporta y el soporte en Meshtastic está en desarrollo/integración progresiva. Antes de montar un nodo de infraestructura, **comprueba que la versión de firmware que vas a usar incluye soporte para tu módulo y tu placa**, muy recomendable para estos chips usar versión 2.8 o superior,  o pregunta en el grupo de la comunidad.
:::

### Ebyte E80 (preferiblemente versión LR2021)

La familia **E80** de Ebyte tiene dos variantes que conviene no confundir:

| Módulo | Chip | Bandas | Potencia de chip | Notas |
| :--- | :--- | :--- | :--- | :--- |
| **E80-900M2212S** ⭐ | **LR2021** (LoRa Plus, 4ª gen.) | Sub-GHz + 2.4 GHz | 22 dBm / 12 dBm | **Opción preferente** |
| **E80-900M2213S** | LR1121 | Sub-GHz + 2.4 GHz | 22 dBm / 13 dBm | Válido, generación anterior |

Ambos son **dual-band**: un mismo módulo puede trabajar en 868 MHz y en 2.4 GHz, lo que encaja perfectamente con la [nueva malla de 2.4 GHz](./2026-09-25-nueva-malla-2G4.md). La versión **LR2021** es la que recomendamos por ser la más reciente: mejor sensibilidad, menor consumo en recepción y compatibilidad con más modulaciones (FLRC, FSK, LR-FHSS…).


### ¿Por qué apostar por el LR2021?

* **Menor consumo en recepción** → baterías y paneles más pequeños para el mismo nodo solar.
* **TCXO integrado en los chips recomendados** → estabilidad de frecuencia con los cambios de temperatura, clave para presets estrechos como SFNarrow.
* **Dual-band** → el mismo hardware sirve para 868 MHz y 2.4 GHz.
* **Más modulaciones** → útil si quieres experimentar con Reticulum, FLRC o enlaces punto a punto de alta velocidad, o experimentar con Z-Wave/ADS-B/etc.
* **Futuro**: es la plataforma sobre la que los fabricantes están sacando sus nuevos productos.

---

## 📐 PCBs de la comunidad compatibles

Estas son las PCBs de nuestra [página de PCBs de la comunidad](/docs/pcbs-comunidad) y los módulos que admiten:

| PCB | HT-RA62 / RA-01SH | E22 | E22P | E80 | LoRa2021 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| [xiaoWa_pcb](https://github.com/gargomoma/xiaoWa_pcb) | ❌ | ✅ | ✅ | ✅ | ❓ |
| [Albatastic PRO](https://github.com/EmilioAL-Git/PCB-Albatastic-PRO) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Albatastic Compact](https://github.com/sqtactical/Albatastic_Node) | ✅ | ✅ | ✅ | ✅ (según versión) | ✅ (según versión) |
| [Albatastic Micro](https://github.com/sqtactical/PCB-Albatastic-micro) | ❌ | ✅ | ✅ | ❌ | ❌ |
| [Albatastic Scout](https://github.com/sqtactical/Albatastic-Scout) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [AlbaPipe](https://github.com/miguelleonmanzano/Albapipe-Meshtastic-Node) | ❌ | ✅ | ✅ | ❌ | ❌ |
| [Pico2_W5500_E22](https://github.com/cvaldess/Pico2_W5500_E22) | ❌ | ✅ | ❓ | ❌ | ❌ |
| [FakeTec](https://github.com/gargomoma/fakeTec_pcb) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Planchatek](https://github.com/incre77/planchatek) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [MASN Solar Node](/docs/guias-diy/guia-masn) | ❌ (Core1262) | ❌ | ❌ | ❌ | ❌ |
| [WashTastic](https://github.com/valzzu/meshtastic-pcbs/tree/main/WashTastic) | ❓ | ❓ | ❓ | ❓ | ❓ |

✅ Compatible · ❌ No compatible · ❓ Sin confirmar

:::tip Ojo con la huella del E80
Revisa en el repositorio de cada PCB **qué variante del E80** está soportada (LR1121 o LR2021) y si hace falta algún cambio en el `variant` del firmware. Si eres autor de alguna de estas PCBs y tu diseño ya admite el E80-900M2212S o el LoRa2021, **avísanos y actualizamos la tabla**.
:::

---

## 🧭 ¿Y ahora qué hago con mis nodos?

1. **Nodos nuevos**: monta directamente un **E80 (LR2021)** o un **LoRa2021** sobre una PCB compatible.
2. **Nodos solares con SX127X**: son los primeros que deberías sustituir; el ahorro de consumo se nota.
3. **Nodos con E22 sin filtrar**: añade un **filtro SAW/cavidad** o planifica el cambio de radio.
4. **Nodos con HT-RA62 en puntos altos**: plantéate el cambio en el próximo mantenimiento.
5. **Nodos con E22P**: si funcionan bien, déjalos; cuando toque renovar, pasa a LR2021.

¿Tienes resultados comparando estas radios en tu zona? ¡Compártelos con la comunidad para ir afinando estas recomendaciones! 📡
