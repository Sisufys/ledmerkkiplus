Improved firmware for the Sähköinsinöörikilta ry's led overall patch. Uses an ISR to handle multiplexing and brightness changing with PWM to make creating new animations easier.
Leds are controlled using function setLed(index, brightness) and the ISR runs in the background making implementing animation logic straightforward.

Videos of implemented animations below:

ripple:

https://github.com/user-attachments/assets/4274de3f-76dc-443d-a33f-1f67575724cf

1d sinewave:

https://github.com/user-attachments/assets/4c4d1f54-9b8f-4299-8541-588a0ade8e89

2d sinewave:

https://github.com/user-attachments/assets/5a482189-afed-417f-ac38-19a0ebee8932

bars:

https://github.com/user-attachments/assets/2eb77614-41fc-4f7e-928f-4cdc1e971d81

pendulum wave:

https://github.com/user-attachments/assets/7b7be2e1-c147-440b-8547-f2385499c917

