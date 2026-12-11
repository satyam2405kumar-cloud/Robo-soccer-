# Robo-soccer-
Robo Soccer  bot  code 
// === RC Car with 6 motors (3 each side) ===
// Hardware: 2x MDD10A + 2x MD10C, FS-i6S receiver, Arduino Nano
// CH2 = Throttle, CH4 = Steering

#define CH2 A0   // Throttle
#define CH4 A1   // Steering

#define L_DIR 4
#define L_PWM 5   // PWM
#define R_DIR 7
#define R_PWM 6   // PWM

const int deadzone = 8;
const int maxPWM = 230;
const int rampStep = 8;                 // max PWM change per loop
const unsigned long FAILSAFE_MS = 300;

unsigned long lastThr = 0, lastYaw = 0;
int curL = 0, curR = 0;                 // signed, -maxPWM..maxPWM

bool readChannel(int pin, int &out, unsigned long &lastOk) {
  unsigned long us = pulseIn(pin, HIGH, 25000);
  if (us < 900 || us > 2100) return false;
  out = constrain(map(us, 1000, 2000, -100, 100), -100, 100);
  lastOk = millis();
  return true;
}

void stopMotors() {
  analogWrite(L_PWM, 0);
  analogWrite(R_PWM, 0);
  curL = curR = 0;
}

int ramp(int current, int target) {
  if (target > current) return min(current + rampStep, target);
  return max(current - rampStep, target);
}

void drive(int l, int r) {
  digitalWrite(L_DIR, l >= 0);
  analogWrite(L_PWM, abs(l));
  digitalWrite(R_DIR, r >= 0);
  analogWrite(R_PWM, abs(r));
}

void setup() {
  Serial.begin(115200);
  pinMode(CH2, INPUT);
  pinMode(CH4, INPUT);
  pinMode(L_DIR, OUTPUT); pinMode(L_PWM, OUTPUT);
  pinMode(R_DIR, OUTPUT); pinMode(R_PWM, OUTPUT);
  stopMotors();
  delay(1000);
}

void loop() {
  static float thrF = 0, yawF = 0;   // filtered values
  int t = (int)thrF, y = (int)yawF;

  readChannel(CH2, t, lastThr);
  readChannel(CH4, y, lastYaw);

  unsigned long now = millis();
  if (now - lastThr > FAILSAFE_MS || now - lastYaw > FAILSAFE_MS) {
    stopMotors();
    return;
  }

  // Smooth + limit sudden jumps (kills random spikes)
  thrF += constrain((t - thrF) * 0.35, -15, 15);
  yawF += constrain((y - yawF) * 0.25, -10, 10);

  int thr = (int)thrF;
  int yaw = (int)yawF;

  if (abs(thr) < deadzone) thr = 0;
  if (abs(yaw) < 12) yaw = 0;        // bigger steering deadzone

  // Gentle steering near center (expo curve)
  yaw = (int)((long)yaw * abs(yaw) / 100);

  // Reduce steering strength at high throttle
  yaw = yaw * (100 - abs(thr) * 4 / 10) / 100;

  // Arcade mix, scaled so nothing clips
  int l = thr + yaw;
  int r = thr - yaw;
  int m = max(abs(l), abs(r));
  if (m > 100) { l = l * 100 / m; r = r * 100 / m; }

  int tgtL = map(l, -100, 100, -maxPWM, maxPWM);
  int tgtR = map(r, -100, 100, -maxPWM, maxPWM);

  curL = ramp(curL, tgtL);
  curR = ramp(curR, tgtR);
  drive(curL, curR);
}
