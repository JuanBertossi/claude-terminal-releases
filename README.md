# Claude Terminal

Una terminal para usar **Claude Code** con más comodidad en Windows: tus chats a un clic en la barra lateral, varias pestañas, skills, y **avisos** de tus tickets de Jira, mails sin leer y reuniones del día.

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)

## Qué tiene

**Chats**
- Los chats de la carpeta en la barra lateral, agrupados (Activos, Fijados, Hoy, Ayer, Esta semana, Anteriores). Clic para retomar, ★ para fijar.
- Se ve cuál está trabajando y cuál espera tu respuesta, con sonido opcional.
- Varias pestañas (**Ctrl+N** / **Ctrl+W**) y pantalla dividida en dos chats (**Ctrl+2**).
- Scroll del chat con la rueda o **RePág / AvPág**.
- Exportar un chat a markdown (**Ctrl+E**).
- Traer a tu PC una sesión de la nube (ver más abajo).

**A mano**
- **Ctrl+K**: un buscador para chats, skills, comandos, tickets y acciones.
- Pestañas de **Skills**, **MCPs** y **Uso** (plan de la sesión y de la semana, tokens y ahorro).
- Abajo: carpeta, rama de git, modelo del chat, uso del plan y versión.
- Pestaña **Nuevo** para generar un proyecto GoodApps.

**Avisos** (**Alt+A**)
- Tickets de Jira, mails sin leer, agenda y aviso antes de cada reunión, también como página web y notificación de Windows.

**Gustos**
- Cuatro temas de color: github, noche, nord y calido (**Ctrl+K** → *tema*).
- Muestra el tema que suena en Spotify, con controles.

## Instalar

1. Andá a [**Releases**](../../releases/latest) y descargá `ClaudeTerminal-Setup-<versión>.exe`.
2. Abrilo. Si Windows muestra **"Windows protegió su PC"**: *Más información* → *Ejecutar de todas formas* (aparece porque el instalador no está firmado).
3. El instalador hace todo solo, sin pedir permisos de administrador. Si te falta **Claude Code**, **Git**, **Windows Terminal** o **Python**, te pregunta si los instala: apretá **Enter** para que sí.
4. Abrí **Claude Terminal** desde el menú Inicio o el escritorio. La primera vez, Claude te pide iniciar sesión en el navegador con tu cuenta de siempre (la misma de Claude Desktop).

Listo. **F1** abre la ayuda en cualquier momento.

## Avisos de Jira, Gmail y Calendar

Usan los conectores de tu cuenta de claude.ai. Si ya los tenés conectados en Claude Desktop, funcionan solos. Si no: claude.ai → *Configuración* → *Conectores* → conectá **Atlassian**, **Gmail** y **Google Calendar**. **Alt+A** abre los avisos.

## Consejo: gastar menos tokens

La skill **Caveman** hace que Claude conteste más corto. No se instala sola; si querés probarla, adentro de Claude Terminal escribí, una línea por vez:

```
/plugin marketplace add JuliusBrussee/caveman
/plugin install caveman@caveman
/caveman ultra
```

## Sesiones de la nube

Trae a tu PC una sesión que empezaste en claude.ai/code o en la pestaña *Code* de Claude Desktop **en la nube**:

1. Parate en la carpeta del proyecto (un clon del mismo repositorio).
2. **Ctrl+K** → *Traer sesión de la nube*.
3. Elegí la sesión en la lista de Claude. Se sigue acá como cualquier chat.

Hace falta la misma cuenta de claude.ai y que la rama de la sesión esté subida. Si tenés cambios sin commitear, Claude pregunta si los guarda con *stash* antes de cambiar de rama; elegí *Exit* si no querés. Las conversaciones de la pestaña *Chat* de Desktop no se pueden traer.

## Actualizar

No hace falta volver a instalar. Cuando hay una versión nueva, la terminal muestra arriba **⬆ versión X · Alt+U**: apretá **Alt+U** y la próxima vez que la abras ya es la nueva.

## Desinstalar

*Configuración de Windows* → *Aplicaciones* → **Claude Terminal** → *Desinstalar*. Claude Code y tus chats no se tocan.

## ¿Y Claude Desktop?

Puede seguir instalado: los dos conviven. Los chats de la barra lateral son los de Claude Code en tu PC; los de Claude Desktop viven en la nube y se siguen viendo ahí.
