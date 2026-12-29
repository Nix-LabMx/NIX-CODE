<div align="center">

# NIX-CODE

### Del primer bloque al primer circuito

Programa con bloques, descubre el código Arduino que generan y prueba tus ideas en tu dispositivo Android o en un Arduino Uno R3.

[![Descargar NIX-CODE 1.9.19 para Android](https://img.shields.io/badge/Descargar_APK-1.9.19-08745B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Nix-LabMx/NIX-CODE/releases/download/v1.9.19/NIX-CODE-1.9.19.apk)
[![Guía de instalación](https://img.shields.io/badge/Gu%C3%ADa_de_instalaci%C3%B3n-202B46?style=for-the-badge)](#instalacion)

**Android 8+** · Uso gratuito · Español e inglés · Tema claro y oscuro

[Primer proyecto](#primer-proyecto) · [Editor](#editor) · [Entorno virtual](#virtual) · [Arduino](#arduino) · [Preguntas frecuentes](#faq)

![Pantalla principal de NIX-CODE 1.9.19 con acceso a los proyectos y la galería](portada.png)

</div>

<a id="primer-proyecto"></a>
## Tu primer proyecto en cinco minutos

¿Puedes hacer que el LED de una placa dé dos destellos cortos y luego haga una pausa larga? Empieza con el ejemplo incluido y cambia una cosa a la vez.

1. Pulsa **Empezar**. El proyecto abre con un ciclo que enciende y apaga el LED integrado.
2. Selecciona **Bloques + Texto**. Cambia la primera espera de un segundo a medio segundo. Observa qué línea cambia a la derecha.
3. Repite la secuencia de encendido y apagado dentro del ciclo. Pon una espera de dos segundos al final para separar cada par de destellos.
4. Ponle el nombre **Doble destello** y pulsa **Guardar**. Para verlo en la placa, sigue la [guía de conexión](#arduino).

> **¿Todavía no tienes placa?** Prueba el [ejercicio del LED virtual](#virtual). Todo ocurre en la pantalla del dispositivo.

<a id="editor"></a>
## Una idea, tres formas de programarla

![Ejemplo de parpadeo del LED integrado con los bloques y el código Arduino a la vista](editor.png)

| Modo | Qué puedes hacer | Pruébalo |
| --- | --- | --- |
| **Bloques** | Encaja piezas de entrada, salida, control, matemáticas y variables. | Arrastra una espera dentro de un ciclo. |
| **Bloques + Texto** | Edita los bloques mientras ves el código generado a su lado. | Cambia el estado del LED y localiza el cambio en el texto. |
| **Texto** | Escribe con el teclado y vuelve a los bloques con **Convertir a bloques**. | Modifica un tiempo de espera y reconstruye el programa visual. |

El editor de texto admite un conjunto de instrucciones de Arduino. Conserva `setup()` y `loop()`. Si la conversión falla, revisa la línea que indica el aviso. Para observar un sensor mientras corre el programa, añade **imprimir** desde **Salida** y abre el **Monitor**.

<a id="virtual"></a>
## Construye un panel de control sin conectar una placa

Abre **Entorno virtual** y arrastra los controles por su encabezado para organizar el tablero. Cada widget tiene un nombre que lo conecta con los bloques rojos del programa.

![Tablero con joystick, pulsador, potenciómetro, LED y buzzer virtuales](virtual.png)

| Entradas | Salidas |
| --- | --- |
| Joystick, pulsador, apagador, potenciómetro, encoder y deslizadores horizontal y vertical | LED virtual de color configurable y buzzer con frecuencia y duración ajustables |

### Reto · Enciende una luz al pulsar un botón

1. En un proyecto nuevo, quita las instrucciones del LED físico y conserva el ciclo **por siempre**.
2. Añade un **Pulsador** y un **LED virtual** al tablero. Usa el engrane de cada uno para nombrarlos `boton` y `luz`.
3. Vuelve al editor. En **Entorno virtual**, coloca dentro del ciclo el bloque que controla el LED `luz`. Usa la lectura de `boton` como estado del LED.
4. Pulsa **Ejecutar** y mantén presionado el pulsador. La luz debería apagarse en cuanto sueltes el botón.

**Siguiente experimento** · Sustituye el pulsador por un apagador. ¿Qué cambia cuando retiras el dedo?

<a id="instalacion"></a>
## Descarga e instalación

| Versión | Plataforma | Archivo |
| --- | --- | --- |
| [1.9.19 · Notas de versión](https://github.com/Nix-LabMx/NIX-CODE/releases/tag/v1.9.19) | Android 8.0 o posterior | **[NIX-CODE-1.9.19.apk](https://github.com/Nix-LabMx/NIX-CODE/releases/download/v1.9.19/NIX-CODE-1.9.19.apk)** |

Abre el APK desde **Descargas** en Android. Si el sistema pide autorización para instalar desde esa aplicación, concede el permiso para completar la instalación. Abre **NIX-CODE** y elige **Iniciar recorrido** para conocer el editor.

> **Antes de reinstalar** · Si Android rechaza la actualización por una firma diferente, exporta tus proyectos como archivos `.nix` antes de desinstalar la versión de prueba. La galería se guarda en los datos locales de la aplicación.

<details>
<summary>Verificar la descarga · SHA-256</summary>

Compara el SHA-256 del APK con este valor y con el que aparece en los archivos de la versión.

```text
fc0c587631d21e8dd81b1851023a07c5f1eab3a88a673bb18594d78af8409232
```

</details>

<a id="arduino"></a>
## Conecta un Arduino Uno R3

**Necesitas** un dispositivo Android con USB Host/OTG, un cable USB de datos y, si los conectores lo requieren, un adaptador OTG. Para preparar la placa por primera vez también necesitas una computadora con Arduino IDE.

| Paso | En la computadora · Preparación inicial |
| :---: | --- |
| 1 | En los ajustes de NIX-CODE, selecciona **Descargar firmware (.ino)** y pasa `NIXFirmware.ino` a la computadora. |
| 2 | En Arduino IDE, instala **Firmata** desde el administrador de bibliotecas.  |
| 3 | Abre el archivo, elige **Arduino Uno** y el puerto de la placa. Sube el firmware y cierra el monitor serie. |

**En Android**, conecta la placa por USB, pulsa **Conectar Arduino** y acepta el permiso. Espera a que aparezca **Conectado** y pulsa **Ejecutar**. El programa se ejecuta en Android y envía instrucciones a la placa a través de NIXFirmware. Mantén el dispositivo conectado durante la actividad.

## Guarda y comparte tus proyectos

- **Guardar** actualiza la copia local. En **Galería** puedes identificar cada proyecto por su nombre, fecha de modificación y vista previa del código.
- **Exportar** crea un archivo `.nix`. Úsalo para entregar una práctica, compartirla con un compañero o conservar un respaldo fuera de la app.
- **Importar .nix** añade el proyecto a la galería del dispositivo que recibe el archivo.

<a id="faq"></a>
## Preguntas frecuentes

<details>
<summary><strong>¿Necesito internet para una clase?</strong></summary>

Una vez instalada la aplicación y preparada la placa, puedes trabajar por USB sin una red local. Para una práctica con widgets virtuales basta con tener la app instalada.

</details>

<details>
<summary><strong>¿Por qué me pide Arduino si ya añadí un LED virtual?</strong></summary>

Revisa si sigue presente el ejemplo del LED integrado. Retira las instrucciones que usan pines físicos y comprueba que el nombre del LED en el bloque coincida con el del tablero.

</details>

<details>
<summary><strong>La placa enciende, pero la aplicación no conecta. ¿Qué reviso?</strong></summary>

Prueba un cable que transmita datos, comprueba la compatibilidad OTG y acepta el permiso USB de Android. Si el puerto aparece pero la conexión falla, verifica que la placa tenga NIXFirmware y consulta el Monitor.

</details>

<details>
<summary><strong>¿Por qué se detiene el programa cuando edito un bloque?</strong></summary>

Al modificar el programa se detiene la ejecución. Pulsa Ejecutar para probar la nueva versión. Si quieres consultar mensajes anteriores sin que se desplace el Monitor, selecciona Auto: No.

</details>

<details>
<summary><strong>¿Cómo cambio el idioma o el tema?</strong></summary>

Toca el logotipo de NIX-CODE para volver al menú y abre Ajustes. Elige español o inglés y el tema claro u oscuro. La app recuerda tus preferencias al cerrarla.

</details>

## Comunidad y colaboración

[Nix-LabMx](https://github.com/Nix-LabMx) mantiene el repositorio oficial de NIX-CODE.

¿Encontraste un problema? [Abre un reporte](https://github.com/Nix-LabMx/NIX-CODE/issues/new) con la versión de Android, el modelo del dispositivo, la placa que usaste y los pasos para reproducirlo. Si el problema aparece al conectar, incluye el mensaje del Monitor.

### Condiciones de uso

Puedes descargar, instalar y usar NIX-CODE gratuitamente. La aplicación es de código cerrado y sus autores se reservan los demás derechos. Los componentes de terceros conservan sus [licencias](THIRD_PARTY_LICENSES.md).

Los archivos que GitHub etiqueta como *Source code* contienen la documentación y las capturas públicas. Para instalar la aplicación, elige el archivo **.apk**.

<div align="center">

**[Descargar NIX-CODE](https://github.com/Nix-LabMx/NIX-CODE/releases/download/v1.9.19/NIX-CODE-1.9.19.apk)** · [Todas las versiones](https://github.com/Nix-LabMx/NIX-CODE/releases) · [Volver al inicio](#nix-code)

</div>

