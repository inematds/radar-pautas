# radar-pautas

[![radar-pautas — las 6 pautas de IA del día](guia/assets/banner-es.jpg)](https://inematds.github.io/radar-pautas/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 Español**

## Qué es

radar-pautas es un script que lee, de una sola vez, unos 20 sitios de noticias sobre inteligencia artificial (blogs de empresas, prensa, Hacker News, Reddit y los proyectos que más estrellas ganaron en GitHub durante la semana) y devuelve los 6 temas más candentes de las últimas 24 horas. Sirve para quienes producen contenido y necesitan decidir rápidamente el tema del día. Reúne la misma noticia publicada en varios sitios, le asigna una puntuación, comprueba si el enlace funciona, avisa si ya hiciste algo parecido y, si lo pides, sugiere un titular, un gancho y un formato en portugués. Necesita Python 3; GitHub CLI (`gh`) y Claude Code son opcionales.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/radar-pautas/guia/es/**

## Usar

```bash
git clone https://github.com/inematds/radar-pautas ~/projetos/radar-pautas
cd ~/projetos/radar-pautas
python3 radar.py --dry          # ver los 6 temas sin guardar
python3 radar.py --angulos      # guardar + titular/gancho/formato en PT (Claude Code)
```

Abre `~/projetos/output/radar-pautas/<data>/radar.html` en el navegador.

| Opción | Hace |
|---|---|
| `--horas 48` | período de tiempo (predeterminado: 24) |
| `--n 8` | cuántos temas (predeterminado: 6) |
| `--angulos` | titular, por qué importa, gancho, formato y palabra, mediante `claude -p` (suscripción) |
| `--sem-github` | sin los repositorios en tendencia |
| `--dry` | solo imprime |

## Cuánto cuesta

La guía y el kit son gratuitos, y el radar básico se ejecuta sin IA y sin clave de API. Solo las sugerencias de titular y gancho, que son opcionales, requieren una suscripción que incluya Claude Code y consumen el límite del plan. Consulta el precio en el sitio oficial.

- **🧠 IA:** Solo con la opción --angulos: Claude Code sugiere titular, por qué importa, gancho, formato y palabra. Es una solicitud por ejecución, con todos los temas juntos.
- **⚙️ Programa, sin IA:** Python lee los sitios, reúne las noticias repetidas, asigna la puntuación, verifica los enlaces y guarda la página con los temas. Nada de esto consume IA.
- **🔌 Servicio externo:** Lee páginas públicas de noticias, sin clave. La búsqueda en GitHub es opcional y usa tu cuenta mediante el programa gh. El kit no usa ninguna API de pago.

## Qué incluye el kit

Este kit te ayuda a decidir rápido el tema del día: reúne las noticias de inteligencia artificial y muestra los temas más relevantes, con el enlace de la fuente. Para eso, recibes lo siguiente:

**Qué hace el radar**

- **[Lector de noticias](radar.py)**: lee de una vez 20 fuentes públicas y separa lo que salió en las últimas 24 horas, o en el período que elijas.
- **[Proyectos en tendencia en GitHub](radar.py)**: busca proyectos de IA creados en los últimos 7 días que ya tienen 300 estrellas o más. Necesita GitHub CLI.
- **[Agrupador con puntuación](radar.py)**: reúne títulos parecidos en un solo tema y asigna una puntuación según la cantidad de fuentes, la novedad y el origen oficial.
- **[Verificación de enlaces](radar.py)**: prueba el enlace de cada tema en el momento y deja fuera el que no tiene ningún enlace que abra.
- **[Sugerencia de enfoque](radar.py)**: sugiere un titular, un gancho (frase de apertura) y un formato en portugués, si lo pides. Usa Claude Code.
- **[Informe del día](radar.py)**: guarda los temas en una página para abrir en el navegador, en un texto y en un archivo de datos.
- **[Aviso de tema repetido](radar.py)**: avisa si el tema se parece a algo de tu lista de producciones, cuando existe en la ubicación que el programa espera.

**Qué viene incluido**

- **[Lista de fuentes](fontes.json)**: guarda los sitios leídos, el peso de cada uno en la puntuación y las palabras que filtran lo que es IA. Se puede editar.
- **[Instrucciones para tu IA](SKILL.md)**: le enseña a Claude Code a ejecutar el radar, leer las puntuaciones y preguntarte qué temas quieres producir.
- **[Programación diaria](systemd)**: ejecuta el radar todos los días a las 7:30 en una computadora con Linux. Viene desactivada; la activas si quieres.

## El proceso, de principio a fin

🧠 sesión con Nei · ⚙️ script/timer · 🤖 `claude -p` (suscripción)

| # | Paso | Comando / qué sucede | Quién |
|---|---|---|---|
| 1 | Recopilación | `radar.py` lee en paralelo los feeds de `fontes.json` (y vuelve a intentarlo cuando el sitio pide que esperes) + `gh search repos` | ⚙️ |
| 2 | Agrupa y puntúa | la misma noticia en varios sitios se convierte en un tema; puntuación según las fuentes, actualidad y fuente oficial | ⚙️ |
| 3 | Comprueba | abre el enlace de cada tema (solo se incluye con un 200) y busca algo parecido en `PRODUCOES-VIDEO.md` | ⚙️ |
| 4 | Ángulo | `--angulos`: titular PT, gancho, formato (r7ex/explicavideo/carrossel) y palabra | 🤖 |
| 5 | Elección | Nei elige qué temas se convertirán en video o carrusel | 🧠 |
| 6 | Informe diario (opcional) | `systemd/radar-pautas.timer` a las 07:30 — **viene desactivado**; activarlo solo con autorización | ⚙️ |

## Fuentes

`fontes.json`: OpenAI, Google AI, Google DeepMind, Hugging Face, NVIDIA, Mistral, GitHub Blog, The Verge, TechCrunch, Ars Technica, Wired, The Decoder, MarkTechPost, MIT News, Simon Willison, Hacker News (más de 150 puntos), r/LocalLLaMA, Tecmundo, Canaltech y Olhar Digital (estos tres filtrados por palabras relacionadas con IA). Probadas el 01/11/2026.

## Límites

- Los feeds fallan de vez en cuando (es normal que falle uno por ronda); el resultado indica cuáles quedaron fuera.
- La agrupación se basa en las palabras del título: a veces agrupa demasiado poco (dos titulares muy distintos sobre el mismo hecho).
- El ángulo solo considera el título y el resumen: los números y hechos siempre se consultan en la fuente abierta.

Licencia: MIT.