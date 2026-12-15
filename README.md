# Dokumentation – Opgave 1

Vi starter med funktionen `setupTimer`, hvor tiden sættes til 15.624 ticks. Det svarer til ét sekund i realtid.

Funktionen `uart_init` initialiserer UART.

Funktionen `uart_getchar` venter på input fra UART og returnerer det indtastede tegn.

Koden nedenfor kontrollerer, om tegnet er et bogstav. Hvis det er et bogstav, skifter den mellem store og små bogstaver:

```c
if ((c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z')) {
    c ^= 0x20;
}
```

Til sidst skriver funktionen `uart_putchar` tegnet ud via UART0.
