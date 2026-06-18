#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

/* ================= PIN DEFINITIONS ================= */
#define STEP_PIN        18
#define DIR_PIN         19
#define EN_PIN          23

#define LIMIT_SW        27
#define LED_PIN         25

#define DWELL_UP_BTN    26
#define DWELL_DOWN_BTN   4

#define MANUAL_BTN      14

#define SDA_PIN         21
#define SCL_PIN         22

/* ================= LCD ================= */
LiquidCrystal_I2C lcd(0x27,16,2);

/* ================= WIFI ================= */
const char* ssid = "udayakumar";
const char* password = "udaya123";
WebServer server(80);

/* ================= JOB VARIABLES ================= */
String customerName = "PSGCT";
String partNumber   = "CT001";

unsigned long dwellTime = 500;
const unsigned long DWELL_MIN = 200;
const unsigned long DWELL_MAX = 5000;
const unsigned long DWELL_STEP = 100;

int stepIndex = 0;
const int steps60 = 200;

bool waiting = false;
unsigned long dwellStart = 0;

bool pieceDone = false;
int completedPieces = 0;
int targetPieces = 5;

/* ================= MODE ================= */
bool autoMode = true;

/* ================= WEB PAGE ================= */
String webpage = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Drill Machine Control</title>

<style>
body{margin:0;background:#0d1117;color:#e6edf3;font-family:Segoe UI,Arial;}
.header{background:#161b22;padding:15px;text-align:center;border-bottom:2px solid #30363d;}
.header h2{margin:5px;color:#58a6ff;}
.header h3{margin:5px;color:#8b949e;}
.container{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:15px;padding:15px;}
.card{background:#161b22;padding:15px;border-radius:12px;box-shadow:0 0 10px #000;text-align:center;}
.card h4{color:#58a6ff;}
.value{font-size:24px;font-weight:bold;margin:5px 0;}
button{padding:12px;font-size:16px;margin:5px;border:none;border-radius:8px;cursor:pointer;}
.green{background:#238636;color:white;}
.red{background:#da3633;color:white;}
.blue{background:#1f6feb;color:white;}
input{padding:8px;font-size:16px;width:80px;text-align:center;border-radius:6px;border:none;}
.done{color:#ffd700;font-size:20px;font-weight:bold;text-align:center;}
canvas{margin-top:10px;}
</style>
</head>

<body>

<div class="header">
<h2>PSG COLLEGE OF TECHNOLOGY</h2>
<h3>AUTOMATIC MULTI PCD DRILL JIG</h3>
</div>

<div class="container">

<div class="card">
<h4>INFO</h4>
Customer: <b id="cust">---</b><br>
Part: <b id="part">---</b><br>
Mode: <b id="mode">---</b>
</div>

<div class="card">
<h4>PRODUCTION</h4>
<div class="value" id="donepcs">0</div>
Completed Pieces<br>
Runtime: <span id="runtime">0</span> sec
</div>

<div class="card">
<h4>DWELL</h4>
<div class="value"><span id="dwell">---</span> ms</div>
<button class="green" onclick="send('inc')">+</button>
<button class="red" onclick="send('dec')">-</button>
</div>

<div class="card">
<h4>MODE</h4>
<button class="green" onclick="send('auto')">AUTO</button>
<button class="red" onclick="send('manual')">MANUAL</button>
</div>

<div class="card">
<h4>TARGET</h4>
<input type="number" id="tval" min="1" max="500" value="5"><br>
<button class="blue" onclick="setTarget()">SET</button>
</div>

<div class="card">
<h4>ANGLE CONTROL</h4>
<div class="value"><span id="angle">0</span>°</div>

<input type="number" id="angval" min="0" max="360" step="60" value="0"><br>
<button class="blue" onclick="setAngle()">GO</button><br>

<button class="green" onclick="send('rotate')">+60°</button>

<canvas id="dial" width="200" height="200"></canvas>
</div>

</div>

<div class="done" id="done"></div>

<script>
function send(cmd){fetch("/"+cmd);}

function setTarget(){
 let v=document.getElementById("tval").value;
 fetch("/setTarget?val="+v);
}

function setAngle(){
 let v=document.getElementById("angval").value;
 fetch("/setAngle?val="+v);
}

const c=document.getElementById("dial");
const x=c.getContext("2d");
const cx=100,cy=100,r=80;

function drawDial(a){
 x.clearRect(0,0,200,200);
 x.beginPath();x.arc(cx,cy,r,0,2*Math.PI);
 x.strokeStyle="#58a6ff";x.lineWidth=3;x.stroke();

 for(let i=0;i<6;i++){
  let ang=(i*60-90)*Math.PI/180;
  x.beginPath();
  x.moveTo(cx+Math.cos(ang)*(r-10),cy+Math.sin(ang)*(r-10));
  x.lineTo(cx+Math.cos(ang)*r,cy+Math.sin(ang)*r);
  x.stroke();
 }

 let na=(a-90)*Math.PI/180;
 x.beginPath();x.moveTo(cx,cy);
 x.lineTo(cx+Math.cos(na)*(r-20),cy+Math.sin(na)*(r-20));
 x.strokeStyle="#ffd700";x.lineWidth=4;x.stroke();
}

function update(){
 fetch("/status").then(r=>r.json()).then(d=>{
  cust.innerHTML=d.customer;
  part.innerHTML=d.part;
  mode.innerHTML=d.mode;
  donepcs.innerHTML=d.donepcs;
  runtime.innerHTML=d.runtime;
  dwell.innerHTML=d.dwell;
  angle.innerHTML=d.angle;
  done.innerHTML=d.done?"✔ ONE PIECE COMPLETE":"";
  drawDial(d.angle);
 });
}

setInterval(update,500);
</script>

</body>
</html>
)rawliteral";

/* ================= SETUP ================= */
void setup() {
  Serial.begin(115200);

  pinMode(STEP_PIN, OUTPUT);
  pinMode(DIR_PIN, OUTPUT);
  pinMode(EN_PIN, OUTPUT);

  pinMode(LIMIT_SW, INPUT_PULLUP);
  pinMode(DWELL_UP_BTN, INPUT_PULLUP);
  pinMode(DWELL_DOWN_BTN, INPUT_PULLUP);
  pinMode(MANUAL_BTN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);

  digitalWrite(DIR_PIN, HIGH);
  digitalWrite(EN_PIN, HIGH);

  Wire.begin(SDA_PIN,SCL_PIN);
  lcd.begin();
  lcd.backlight();
  lcd.clear();

  WiFi.softAP(ssid,password);

  lcd.setCursor(0,0);
  lcd.print("IP:");
  lcd.setCursor(0,1);
  lcd.print(WiFi.softAPIP());

  server.on("/", [](){ server.send(200,"text/html",webpage); });

  server.on("/inc", [](){ if(dwellTime<DWELL_MAX) dwellTime+=DWELL_STEP; server.send(200,"text/plain","OK"); });
  server.on("/dec", [](){ if(dwellTime>DWELL_MIN) dwellTime-=DWELL_STEP; server.send(200,"text/plain","OK"); });

  server.on("/auto", [](){ autoMode=true; server.send(200,"text/plain","AUTO"); });
  server.on("/manual", [](){ autoMode=false; server.send(200,"text/plain","MANUAL"); });

  server.on("/rotate", [](){
    if(!autoMode){
      rotate60();
      stepIndex++;
      if(stepIndex>=6) stepIndex=0;
      checkPieceDone();
    }
    server.send(200,"text/plain","ROTATED");
  });

  server.on("/setAngle", [](){
    if(server.hasArg("val") && !autoMode){
      int targetAngle = server.arg("val").toInt();

      if(targetAngle < 0) targetAngle = 0;
      if(targetAngle > 300) targetAngle = 300;

      int targetIndex = targetAngle / 60;
      int stepsToMove = targetIndex - stepIndex;
      if(stepsToMove < 0) stepsToMove += 6;

      for(int i=0;i<stepsToMove;i++){
        rotate60();
        stepIndex++;
        if(stepIndex>=6) stepIndex=0;
      }
      checkPieceDone();
    }
    server.send(200,"text/plain","ANGLE SET");
  });

  server.on("/setTarget", [](){
    if(server.hasArg("val")){
      int v=server.arg("val").toInt();
      if(v>=1 && v<=500) targetPieces=v;
    }
    server.send(200,"text/plain","TARGET SET");
  });

  server.on("/status", [](){
    float runtime=(6*dwellTime)/1000.0;
    String json="{";
    json+="\"customer\":\""+customerName+"\",";
    json+="\"part\":\""+partNumber+"\",";
    json+="\"mode\":\""+String(autoMode?"AUTO":"MANUAL")+"\",";
    json+="\"donepcs\":"+String(completedPieces)+",";
    json+="\"runtime\":"+String(runtime,1)+",";
    json+="\"dwell\":"+String(dwellTime)+",";
    json+="\"angle\":"+String(stepIndex*60)+",";
    json+="\"done\":"+String(pieceDone?"true":"false");
    json+="}";
    server.send(200,"application/json",json);
  });

  server.begin();
}

/* ================= LOOP ================= */
void loop() {
  server.handleClient();

  if(digitalRead(DWELL_UP_BTN)==LOW){ if(dwellTime<DWELL_MAX) dwellTime+=DWELL_STEP; delay(200); }
  if(digitalRead(DWELL_DOWN_BTN)==LOW){ if(dwellTime>DWELL_MIN) dwellTime-=DWELL_STEP; delay(200); }

  if(!autoMode && digitalRead(MANUAL_BTN)==LOW){
    delay(50);
    rotate60();
    stepIndex++;
    if(stepIndex>=6) stepIndex=0;
    checkPieceDone();
    while(digitalRead(MANUAL_BTN)==LOW);
  }

  if(autoMode && digitalRead(LIMIT_SW)==LOW && !waiting && !pieceDone){
    waiting=true;
    dwellStart=millis();
    digitalWrite(LED_PIN,HIGH);
  }

  if(waiting && millis()-dwellStart>=dwellTime){
    waiting=false;
    digitalWrite(LED_PIN,LOW);
    rotate60();
    stepIndex++;
    if(stepIndex>=6) stepIndex=0;
    checkPieceDone();
  }

  handleLCD();
}

/* ================= MOTOR ================= */
void rotate60(){
  digitalWrite(EN_PIN, LOW);
  for(int i=0;i<steps60;i++){
    digitalWrite(STEP_PIN,HIGH);
    delayMicroseconds(800);
    digitalWrite(STEP_PIN,LOW);
    delayMicroseconds(800);
  }
  digitalWrite(EN_PIN,HIGH);
}

/* ================= PIECE DONE ================= */
void checkPieceDone(){
  if(stepIndex>=6){
    stepIndex=0;
    pieceDone=true;
    completedPieces++;

    if(autoMode && completedPieces>=targetPieces){
      autoMode=false;
    }

    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("ONE PIECE");
    lcd.setCursor(0,1);
    lcd.print("COMPLETE");
    delay(2000);

    pieceDone=false;
  }
}

/* ================= LCD ================= */
void handleLCD(){
  static bool firstRun = false;

  if(!firstRun){
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("PSG COLLEGE OF");
    lcd.setCursor(0,1);
    lcd.print("TECHNOLOGY");
    delay(2000);

    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("AUTOMATIC MULTI");
    lcd.setCursor(0,1);
    lcd.print("PCD DRILL - JIG");
    delay(2000);

    firstRun = true;
    lcd.clear();
  }

  lcd.setCursor(0,0);
  lcd.print("DWELL:");
  lcd.print(dwellTime);
  lcd.print(" MS  ");

  lcd.setCursor(0,1);
  lcd.print("PIECES:");
  lcd.print(completedPieces);
  lcd.print("   ");
}
