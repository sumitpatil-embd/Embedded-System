# Embedded-System

#include <stdint.h>

// Define LED pin (example)
#define LED_PIN 0

// Function prototypes
void delay_ms(unsigned int ms);

int main(void)
{
    // Configure LED pin as output
    DDRB |= (1 << LED_PIN);   // For AVR microcontrollers

    while(1)
    {
        PORTB ^= (1 << LED_PIN);  // Toggle LED

        delay_ms(500);            // 500 ms delay
    }

    return 0;
}

// Simple software delay

