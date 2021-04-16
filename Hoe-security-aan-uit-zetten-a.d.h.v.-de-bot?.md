# Hoe security aan-uit zetten a.d.h.v. de bot?

Als we de wiki "Hoe de bot een bericht laten sturen wanneer er beweging wordt gedetecteerd?" gelezen hebben merken we op dat er geen commando gebruikt wordt om de bewegingsdetectie aan of uit te zetten. Daarom wordt in dit wiki uitgelegd hoe je de bewegingsdetectie in/uit kunt schakelen. 

Eerst moeten we een commando aanmaken die het de beveiliging in/uit schakelt. Dit stukje code controleert ook of de beveiliging al actief is. Dan print hij "Alarm is al ingeschakeld". 
```python
@bot.command()
async def beveiliging(ctx, alarm : str):
    """Het alarm wordt aan en uit gezet (aan/uit)."""
    alarm = alarm.lower()
    global alarmActief
    if alarm == 'aan' and alarmActief == 0:
        alarmActief = 1
        await ctx.send('Alarm wordt ingeschakeld')
    elif alarm == 'uit' and alarmActief == 1:
        alarmActief = 0
        await ctx.send("Alarm wordt uitgeschakeld")
    elif alarm == 'aan' and alarmActief == 1:
        await ctx.send('Alarm is al ingeschakeld')
    elif alarm == 'uit' and alarmActief == 0:
        await ctx.send('Alarm is al uitgeschakeld')
    else:
        await ctx.send('Commando niet herkend: gebruik aan/uit')
```