// Motor 1 pins
const int motor1Pin1 = 32;  // IN1


const int motor1Pin2 = 33;  // IN2

// Motor 2 pins

const int motor2Pin1 = 26;  // IN3

const int motor2Pin2 = 14;  // IN4

void setup() {

  // Set motor pins as outputs

  pinMode(motor1Pin1, OUTPUT);

  pinMode(motor1Pin2, OUTPUT);

  pinMode(motor2Pin1, OUTPUT);

  pinMode(motor2Pin2, OUTPUT);

}

void loop() {

  // Run Motor 1 forward

  digitalWrite(motor1Pin1, HIGH);

  digitalWrite(motor1Pin2, LOW);

  delay(4000);

  digitalWrite(motor1Pin1, LOW);

  digitalWrite(motor1Pin2, LOW);

  delay(1000);

  // Run Motor 2 backward

  digitalWrite(motor2Pin1, LOW);

  digitalWrite(motor2Pin2, HIGH);

  delay(2700);  // Run for 3 seconds

  digitalWrite(motor2Pin1, LOW);

  digitalWrite(motor2Pin2, LOW);

  delay(1000);  // Run for 3 seconds

}


