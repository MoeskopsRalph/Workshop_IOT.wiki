# Hoe de bot een bericht laten sturen wanneer er beweging wordt gedetecteerd?
De bot moet een bericht kunnen sturen wanneer er beweging wordt gedetecteerd door de bewegingssensor. Dit betekend dat er deze keer geen commando moet worden aangemaakt. Want het is deze keer niet een lid op de server maar de bot zelf die bepaalt wanneer er een bericht gestuurd moet worden. Om beweging te kunnen detecteren zal er gebruikt gemaakt worden van de PIR bewegingssensor. 

De eerste stap in de code is het declareren van de  bewegingssensor. Merk op dat de sensor op pin 26 is de declareert (pin 26 is waar de sensor op het PCB aangesloten is): 
```python
#PIR declareren
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
pir_sensor = 26 #GPIO voor pir sensor
GPIO.setup(pir_sensor, GPIO.IN, GPIO.PUD_DOWN) #voor ruis weg te werken
current_state = 0
```
De volgende stap is het stukje code schrijven dat een bericht stuurt naar de server bij beweging. 
```python
#Stuurt "motion detected" bij beweging
async def motionDetection():
    await bot.wait_until_ready()
    channel = bot.get_channel(823209053072523287) # replace with channel ID that you want to send to
    msg_sent = False

    while True:
        try:
            time.sleep(0.1)
            current_state = GPIO.input(pir_sensor)
            if current_state == 1:
                if not msg_sent:
                    await channel.send('Motion Detected')
                    msg_sent = True
                else:
                    msg_sent = False
                time.sleep(4) # wait 4 seconds for PIR to reset.
        except KeyboardInterrupt:
            GPIO.cleanup()
        await asyncio.sleep(1)
```

