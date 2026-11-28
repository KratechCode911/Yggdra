# Yggdra

**Dale vida a tu escritorio.**

[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?logo=windows)](#requisitos) [![Versión](https://img.shields.io/badge/version-1.0.0--rc.1-orange)](https://github.com/KratechCode911/Yggdra/releases/tag/v1.0.0-rc.1) [![Estado](https://img.shields.io/badge/estado-pre--release-orange)](#estado-del-desarrollo)

![Yggdra — Dale vida a tu escritorio](assets/social-preview.png)

Yggdra es una aplicación de escritorio para Windows que transforma la personalización con fondos de pantalla dinámicos e interactivos. Inspirada en Yggdrasil, el árbol de la vida de la mitología nórdica, busca combinar modernidad, estabilidad, personalización y eficiencia.

Su objetivo es convertirse en una alternativa ligera y moderna a Wallpaper Engine y Lively Wallpaper, prestando atención al consumo de CPU, RAM, GPU y VRAM sin sacrificar la experiencia visual. Está pensada para usuarios convencionales, jugadores y entusiastas de la personalización, con una experiencia que aspira a adaptarse a diferentes equipos.

> Esta publicación contiene un build de pre-lanzamiento. El ZIP recibido incluye el ejecutable y sus dependencias, pero no el código fuente, documentación funcional, capturas reales ni instalador. Por eso, las funciones detalladas que no pueden comprobarse a partir del paquete se presentan como objetivos, no como capacidades confirmadas.

## Descarga

Descarga **[Yggdra 1.0.0-rc.1 para Windows x64](https://github.com/KratechCode911/Yggdra/releases/tag/v1.0.0-rc.1)** desde GitHub Releases. Consulta el SHA-256 publicado en las notas de la versión antes de instalar.

## Instalación y primer inicio

1. Descarga el ZIP de la versión.
2. Extrae la carpeta completa en una ubicación local. No ejecutes el programa desde dentro del ZIP.
3. Ejecuta `Yggdra.exe`.
4. Para desinstalar esta versión portátil, cierra Yggdra y elimina la carpeta extraída.

No hay instalador MSI/EXE independiente incluido en el paquete recibido.

## Requisitos

- Windows de 64 bits (el paquete contiene runtime `win-x64`).
- El build incluye .NET 8 Desktop Runtime 8.0.6; no debería requerir una instalación separada de ese runtime.
- Espacio para descargar el ZIP (aprox. 158 MiB) y extraerlo (aprox. 379 MiB).
- Windows 10/11, GPU mínima y requisitos de memoria no se pudieron confirmar con los archivos proporcionados.

## Funciones verificadas en el paquete

El paquete incluye una aplicación WPF/.NET 8 con identidad de producto Yggdra, bibliotecas de LibVLCSharp, NAudio y WebView2, recursos de iconos activos/en pausa y bibliotecas nativas VLC x64/x86. La presencia de una dependencia no confirma por sí sola una función expuesta o funcional en la aplicación.

La lista promocional del proyecto contempla fondos animados, múltiples monitores, biblioteca y favoritos, controles de reproducción/FPS/volumen, pausas inteligentes y gestión de energía. Esos comportamientos no se pueden verificar con el build empaquetado y se mantienen como **por confirmar** hasta que exista documentación funcional o código fuente revisable.

## Formatos multimedia

El paquete integra VLC, pero no incluye una lista verificada de formatos admitidos ni pruebas por formato. La compatibilidad puede depender del códec y del sistema. Los formatos compatibles están **por confirmar**.

## Estado del desarrollo

Pre-lanzamiento `1.0.0-rc.1`, según los metadatos del ejecutable. Se publica como artefacto binario reproducible por descarga, no como repositorio de código fuente. No se declara estable ni se garantiza compatibilidad con todos los equipos.

## Problemas y limitaciones conocidos

- No se proporcionó el código fuente ni el proceso de compilación.
- No se proporcionaron capturas reales, por lo que no se incluyen imágenes de interfaz.
- No se proporcionó instalador ni una lista de requisitos detallada.
- Las funciones de producto y formatos soportados requieren confirmación del desarrollador.
- El ZIP incluye dependencias de terceros; revisa sus avisos de licencia en el paquete cuando estén disponibles.
- No se encontró una licencia del proyecto en el material recibido. Todos los derechos del código y la marca permanecen reservados hasta que el titular publique una licencia. No reutilices ni redistribuyas el código sin autorización.

## Hoja de ruta

- Publicar el código fuente y las instrucciones de compilación.
- Documentar y validar las funciones presentes en esta versión.
- Añadir capturas auténticas de la aplicación.
- Documentar requisitos y formatos multimedia probados.
- Publicar avisos de licencias de dependencias y definir la licencia del proyecto.
- Mejorar el empaquetado y el proceso de actualización.

## Preguntas frecuentes

**¿Dónde está el código fuente?** No venía incluido en el ZIP recibido; esta publicación contiene únicamente la distribución compilada.

**¿Hay instalador?** No. La distribución es portátil y se entrega como ZIP.

**¿La aplicación admite varios monitores o pausa en juegos?** Son objetivos anunciados, pero no confirmados con el material disponible.

**¿Qué licencia tiene?** El paquete no incluye una licencia del proyecto. Consulta con el desarrollador antes de reutilizarlo.

## Reportar errores

Abre un [reporte de error](https://github.com/KratechCode911/Yggdra/issues/new?template=bug_report.yml) e incluye Windows y su versión, pasos para reproducir, resultado esperado/real y registros relevantes. No adjuntes contraseñas, tokens ni datos personales. Issues es el canal público; no publiques vulnerabilidades de seguridad allí.

## Créditos

Desarrollador: [KratechCode911](https://github.com/KratechCode911). Yggdra incorpora bibliotecas externas como .NET, LibVLCSharp, NAudio y Microsoft WebView2; consulta sus avisos y licencias respectivos. La inclusión de estos nombres no implica afiliación.

## Licencia

No se encontró una licencia de Yggdra en el material proporcionado. No se ha añadido una licencia nueva ni se ha cambiado una existente. El uso y la redistribución del proyecto quedan sujetos a la autorización del titular hasta que se publique una licencia.


