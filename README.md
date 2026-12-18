# Claude Terminal

Una terminal para usar **Claude Code** con más comodidad en Windows: tus chats a un clic en la barra lateral, varias pestañas, skills, y **avisos** de tus tickets de Jira, mails sin leer y reuniones del día.

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)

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

## Actualizar

No hace falta volver a instalar. Cuando hay una versión nueva, la terminal muestra arriba **⬆ versión X · Alt+U**: apretá **Alt+U** y la próxima vez que la abras ya es la nueva.

## Desinstalar

*Configuración de Windows* → *Aplicaciones* → **Claude Terminal** → *Desinstalar*. Claude Code y tus chats no se tocan.

## ¿Y Claude Desktop?

Puede seguir instalado: los dos conviven. Los chats de la barra lateral son los de Claude Code en tu PC; los de Claude Desktop viven en la nube y se siguen viendo ahí.
