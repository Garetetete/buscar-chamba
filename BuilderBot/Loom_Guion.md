Lis# Loom para BuilderBot Pro — guion y comandos

> Demo principal: `manukora-sop-briefing` (repo público). Mención corta, sin mostrar nada: el
> barrido de vacantes. Duración objetivo: **2:30**. En inglés, con tu voz; cámara opcional.
> El Loom tiene que quedar **público** antes de enviarlo.

## Antes de grabar (5 minutos)

**Qué abrir, y nada más:**

1. **Navegador, una ventana nueva** con solo estas pestañas (ni Gmail, ni Get on Board, ni nada
   personal; el Gmail conectado es de otra persona y no puede aparecer):
   - https://github.com/Garetetete/manukora-sop-briefing — el README con el diagrama
   - https://github.com/Garetetete/manukora-sop-briefing/blob/main/output/sop-briefing-2026-03.md
     — el informe generado
2. **VS Code abierto solo en la carpeta** `D:\Pruebas\BuscarChamba\manukora-sop-briefing`
   (no en `BuscarChamba`, porque el explorador mostraría `buscar-chamba` y el ejercicio de
   JustInsurance). Deja abierto `sop/narrative.py` en la línea 590 (`generate_briefing`).
3. **Terminal (PowerShell)** con letra grande (`Ctrl` + `+` tres o cuatro veces):

```powershell
cd D:\Pruebas\BuscarChamba\manukora-sop-briefing
cls
```

**Revisa también:**
- Notificaciones de Windows apagadas (Inicio → "Asistente de concentración" / "No molestar").
- Nada de tokens ni variables de entorno en pantalla. No corras `set`, `env` ni `echo $env:...`.
- Haz una grabación de prueba de 10 segundos para revisar el micrófono.

## Los comandos, en orden

Todos probados el 2 de noviembre en tu máquina (Python 3.12): sin API key, sin internet, cada
uno tarda menos de 5 segundos.

| # | Comando | Qué se ve |
|---|---|---|
| 1 | `python -m sop.cli --template-only` | 12 SKUs leídos, 4 recomendaciones de pedido, 2 en vigilancia, 3 decisiones, 3 conflictos de datos |
| 2 | `python ..\buscar-chamba\BuilderBot\demo_guard.py` | Los 3 casos del guardia: modelo honesto, modelo que se corrige y modelo que insiste en inventar |
| 3 | `python -m pytest -vv -k "invented or hallucin or degrades"` | 5 pruebas del guardia con nombres legibles: "a hallucinated number triggers a retry", "persistent hallucination falls back to the template", "a failing provider degrades instead of crashing" |
| 4 | `python -m pytest` | `77 passed` |

**Qué hace `demo_guard.py`:** cambia el modelo real por uno guionizado que devuelve respuestas
fijas. Así el guardia actúa en vivo sin API key y sin esperas. Lo dices en voz alta en el video
("I swapped the real model for a fake one"); no es un truco, es como lo prueban las pruebas.

## El guion

No lo leas palabra por palabra: ten esta hoja al lado y cuenta cada bloque como se lo contarías
a un amigo. Si te equivocas, sigue; Loom deja recortar el principio y el final.

**[0:00–0:15] · Cámara encendida · pestaña del README**

Hey, I'm Saúl, I'm a developer from Colombia. I want to show you something I built. And the part
I like the most: what happens when the AI gets it wrong.

**[0:15–0:40] · Baja al diagrama del README · si quieres, apaga la cámara aquí**

So, this came from a brief from Manukora, a honey brand. Every month somebody takes a sales and
inventory spreadsheet and turns it into a report for the executives. By hand that's hours of
work, and it's really easy to mess up a number. So I made one rule: Python does all the math.
The model only writes the text.

**[0:40–1:00] · Terminal → comando 1 · luego, un segundo en la pestaña del informe**

It's just one command. It reads twelve products, works out the demand and how long the stock
will last, and tells you what to reorder. Four products here, sorted by how much money is at
risk. And look, I didn't even use an API key for this. If there's no model, you still get the
whole report from a template.

**[1:00–1:40] · Terminal → comando 2 · señala cada caso mientras sale**

OK, now the fun part. Models make up numbers, we all know that. So I check every number the
model writes against the numbers Python calculated. For this demo I swapped the real model for
a fake one with fixed answers, so you can see it happen.

First one: the model tells the truth. It goes through.

Second one: the model invents fifty-two thousand dollars. That gets rejected, I send it a
correction, and the second try comes back clean.

Third one: the model just keeps inventing. So I don't send a wrong report. It goes back to the
template. You get a simpler report, but never a wrong one.

**[1:40–1:55] · VS Code en `generate_briefing` → terminal, comandos 3 y 4**

And this is the whole thing: try, check, try one more time, and if that fails, use the
template. Every one of those paths has a test. Seventy-seven tests, and they run on Linux, Mac
and Windows every time I push.

**[1:55–2:15] · Puedes volver a la cámara o dejar el README de fondo**

This is how I work every day, with Claude Code. For example, I've got my own job search running
on it: six sources, it removes the duplicates, and it tries again when an API tells it to slow
down. Claude writes a lot of the code. I read it, and what ships is on me.

**[2:15–2:30] · Cierre**

For your team it'd be the same idea. Say a GoHighLevel webhook fails, or a Stripe token
expires. The agent notices, tries again, and if it still can't fix it, it tells a person. It
doesn't just fail quietly. Thanks for watching!

## No decir ni mostrar

- Nada de SASOFTCO: ni pantallas, ni nombre del producto, ni clientes.
- Nada del ejercicio de JustInsurance.
- Nada del bot del juego.
- No digas que fue una prueba de contratación ni cómo terminó. "A brief from Manukora" es
  verdad y basta. Si en la llamada preguntan, lo cuentas tal cual.
- No muestres archivos de `buscar-chamba`: el barrido se menciona, no se enseña.

## Después de grabar

1. Recorta el inicio y el final en Loom.
2. Compartir → **Anyone with the link** (público). Ábrelo en una ventana de incógnito para
   comprobar que se ve sin iniciar sesión.
3. Pega el enlace en el formulario: https://builderbot.techfektor.com/ai-builder
4. Avísame para registrarlo en `Postulaciones.md`.
