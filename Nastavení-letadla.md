SP Racing F3

Zdroje: [Issue 1323](https://github.com/cleanflight/cleanflight/issues/1323)

Originální resource

    resource BEEPER 1 C15
    resource MOTOR 1 A06
    resource MOTOR 2 A07
    resource MOTOR 3 A11
    resource MOTOR 4 A12
    resource MOTOR 5 B08
    resource MOTOR 6 B09
    resource MOTOR 7 A02
    resource MOTOR 8 A03
    resource PPM 1 A00
    resource PWM 1 A00
    resource PWM 2 A01
    resource PWM 3 B11
    resource PWM 4 B10
    resource PWM 5 B04
    resource PWM 6 B05
    resource PWM 7 B00
    resource PWM 8 B01
    resource SONAR_TRIGGER 1 B00
    resource SONAR_ECHO 1 B01
    resource SERIAL_TX 1 A09
    resource SERIAL_TX 2 A14
    resource SERIAL_TX 3 B10
    resource SERIAL_TX 11 B05
    resource SERIAL_TX 12 B01
    resource SERIAL_RX 1 A10
    resource SERIAL_RX 2 A15
    resource SERIAL_RX 3 B11
    resource SERIAL_RX 11 B04
    resource SERIAL_RX 12 B00
    resource I2C_SCL 1 B06
    resource I2C_SDA 1 B07
    resource LED 1 B03
    resource SPI_SCK 2 B13
    resource SPI_MISO 2 B14
    resource SPI_MOSI 2 B15

Po úpravě

    resource MOTOR 1 A06
    resource MOTOR 2 A07
    resource SERVO 1 A11
    resource SERVO 2 A12
    resource SERVO 3 B08
    resource SERVO 4 B09
    resource SERVO 5 A02
    resource SERVO 6 A03

výtah nastavení flaperonů

    # mixer
    mixer CUSTOMAIRPLANE
    mmix reset
    mmix 0 1.000 0.000 0.000 0.000
    smix reset
    smix 0 2 0 100 0 0 100 0  #Left Aileron
    smix 1 3 0 100 0 0 100 0  #Right Aileron
    smix 2 4 2 100 0 0 100 0  #Rudder
    smix 3 5 1 100 0 0 100 0  #Elevator
    smix 4 2 9 -30 0 0 100 0  #Left Flapperon
    smix 5 3 9 30 0 0 100 0  #Right Flapperon

Rules 4 and 5 give flapperon functionality to the servos 2 and 3 using AUX 2 at 30%.
