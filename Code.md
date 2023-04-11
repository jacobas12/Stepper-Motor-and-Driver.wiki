#include <avr/io.h>
#include <util/delay.h>

#define SENSOR_PORT PORTC
#define SENSOR_DDR DDRC
#define SENSOR_PIN1 PC0
#define SENSOR_PIN2 PC1

#define THRESHOLD 500

uint8_t stepIndex = 0;

#define STEPS_PER_REV 200
#define MOTOR_SPEED 10

void setup() {


  // Set the sensor pin as input
  SENSOR_DDR &= ~(1 << SENSOR_PIN1);
  SENSOR_DDR &= ~(1 << SENSOR_PIN2);

  // Enable pull-up resistor on the sensor pin
  SENSOR_PORT |= (1 << SENSOR_PIN1);
  SENSOR_PORT |= (1 << SENSOR_PIN2);
}

int analogRead(uint8_t pin) {
  // Configure the ADC
  ADMUX = (1 << REFS0) | (pin & 0x07);
  ADCSRA = (1 << ADEN) | (1 << ADSC) | (1 << ADPS2) | (1 << ADPS1) | (1 << ADPS0);

  // Wait for the ADC to complete
  while (ADCSRA & (1 << ADSC)) {}

  // Return the ADC value
  return ADC;
}

int main(void)
{
    int isLeft = 1;
    // Set up the pins for the stepper motor
    DDRB |= (1 << PB0) | (1 << PB1) | (1 << PB2) | (1 << PB3);
	
    // Configure the motor sequence
    const int motor_seq_forward[4] = {0b0001, 0b0010, 0b0100, 0b1000};
    const int motor_seq_reverse[4] = {0b0001, 0b0010, 0b0100, 0b1000};

    uint8_t seq_idx = 0;
	
    while (1)
    {
	int lightIntensity1 = analogRead(SENSOR_PIN1);
	int lightIntensity2 = analogRead(SENSOR_PIN2);

	if (lightIntensity1 > THRESHOLD && lightIntensity2 < THRESHOLD && isLeft == 1) {
		for (int i = 0; i < STEPS_PER_REV; i++) {
       			// Step the motor forward
        		PORTB = motor_seq_forward[seq_idx];
		
        		seq_idx = (seq_idx + 1) % 4;
        		_delay_ms(MOTOR_SPEED/2);
			PORTB = motor_seq_forward[seq_idx];
			seq_idx = (seq_idx + 1) % 4;
        		_delay_ms(MOTOR_SPEED/2);
			PORTB = motor_seq_forward[seq_idx];
			seq_idx = (seq_idx + 1) % 4;
        		_delay_ms(MOTOR_SPEED/2);
			isLeft = 0;
		}
	}
	if (lightIntensity2 > THRESHOLD && lightIntensity1 < THRESHOLD && isLeft == 0) {
		for (int i = 0; i < STEPS_PER_REV; i++) {

			// Step the motor backward
			seq_idx = (seq_idx - 1+4) % 4;
			
			PORTB = motor_seq_reverse[seq_idx];

			_delay_ms(MOTOR_SPEED/2);
			seq_idx = (seq_idx - 1+4) % 4;
			
			PORTB = motor_seq_reverse[seq_idx];

			_delay_ms(MOTOR_SPEED/2);
			seq_idx = (seq_idx - 1+4) % 4;
			
			PORTB = motor_seq_reverse[seq_idx];

			_delay_ms(MOTOR_SPEED/2);

			isLeft = 1;
		}
	}



    }
    return 0;
}
