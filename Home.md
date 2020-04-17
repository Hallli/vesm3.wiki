i.	Hver er helsti munurinn á Character LCDs og Graphical LCDs?
Graphical lcd er með einn stóran grid af pixlum og t.d á myndinni er hún 128x64 og svo getur hún sýnt texti og myndir en character lcd erm un minna og ´synir ekkert mikið miðað við graphical.
ii.	Hvað gerir RS pinninn á LCD?
RS pinninn  lætur ‘microcontroller’ segja LCD-skjánum hvort hann vilji sýna þessi gögn t.d ASCII eða hvort að það sé ‘command byte’ 
iii.	Afhverju þarf að tengja RW pinna í jörð ef við erum ekki að nota hann?
RW er ekki þörf ef ef maður er bara að fara skrifa á skjáinn, svo að maður getur bara sett það í jörðu
iv.	Hvað er hægt að birta marga stafi í LCD1602?
‘32
v.	Ahverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!
Hver pinni gerir sitt hlutverk. Vinna saman og blalbla d RS, EN, and RW. D0-D7 are the pins that have the raw data we send to the display. TheRS pin lets the microcontroller tell the LCD whether it wants to display that data (as in, an ASCII character) or whether it is a command byte (like, change posistion of the cursor). The EN pin is the 'enable' line we use this to tell the LCD when data is ready for reading. The RW pin is used to set the direction - whether we want to write to the display (common) or read from it (less common)


[LCD tinkercad](https://www.tinkercad.com/things/il2fmZWcmZn-exquisite-juttuli-jaiks/editel?sharecode=yvJv-xVdjHvXNIrLRQQOOiyySAmy4RNTzB1TpH8hrZg)










3.2

i.	Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?

Skrefmótorinn er motor sem er nú frekar nákvæmur og hann snýr í litlum skrefur annað en að snúa stanslaust 
ii.	Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?

Servo motorinn er motorinn sem að við notuðum til að láta jólasveinin veifa í lokaverkefni í VESM í fyrsta önn, servo motorinn tekur inn 3 víra. Hann er lika samsettur af gírbúnaði og allskonar sem dc motor er ekki með

iii.	Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?

DC Mótorinn tekur inn vo víra sem maður tengir og það eru 5v og ground semsagt rafmagn og jörð, það fer eftir hvað þú setir inn, - í + og hinseginn

iv.	Hvað gerir transistor?

Transistor er getur annaðhvort verið ‘Amplifier’ eða ‘Switch’

v.	Hver er munurinn á NPN og PNP transistorum?

PNP er einmitt öfugt vip NPN. ef straumur fer á PNP  þá kemur rafmagn en NPN er öfugt. Mikið sagt um það hér “The main difference between the NPN and PNP transistor is, an NPN transistor turns on when the current flows through the base of the transistor. In this type of transistor, the current flows from the collector (C) to the emitter (E). A PNP transistor turns ON, when there is no current at the base of the transistor.”
 
1.	Fylgdu Lesson 13. DC Motors og settu hann upp í TinkerCad. Búinn




2.	Svaraðu eftirfarandi spurningum:
i.	Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?

Hann gefur gildin fra 0 upp í 255 og það lætur hann vera styttri eða lengri
ii.	Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?
Transistor :Til þess að taka ekki miklu rafmagni frá Arduino 
Diode: notum það til þess að verja Arduino-ið sjálft svo að það verður of mikill móttstraumur sem fér í hann

3.	Fylgdu Lesson 13. DC Motors verklega með brauðbretti, DC motor og íhlutum.


[3.2 tinkercad](https://www.tinkercad.com/things/bZd478uMmv7-funky-snaget/editel?sharecode=udy5VT_z2N9pjE9Olqwm0ehAbcynM_gltuxzud-_-z8)











3.3
1.	
i.	Hvað er hægt að gera með L293D?
Þetta útskýrir frekar vel, veit ekki hvernig ég á að skrif aþetta á íslensku án þess að þetta yrði óskyljanlegt
„The L293D is designed to provide bidirectional drive currents of up to 600-mA at voltages from 4.5 V to 36 V.“
L293D getur gert allt þetta fyrir neðan
•	Wide Supply-Voltage Range: 4.5 V to 36 V
•	Separate Input-Logic Supply
•	Internal ESD Protection
•	High-Noise-Immunity Inputs
•	Output Current 1 A Per Channel (600 mA for L293D)
•	Peak Output Current 2 A Per Channel (1.2 A for L293D)
•	Output Clamp Diodes for Inductive Transient Suppression (L293D)



ii.	Hver er munurinn á L293 or L293D?
L293 er hannað til þess að geta tekið upp í 1 A og Voltages frá 4.5 V yfir í 36 V.
L293D er hannað til þess að geta tekið upp í 600-mA og voltages frá 4.5 V til 36 V

Og “Both devices are designed to drive inductive loads such as relays, solenoids, DC and bipolar stepping motors, as well as other high current / high voltage loads in positive supply applications.”



iii.	Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge
hraðinn er stilltur með því að nota analogWrite til að virkja pinnann.
digitalWrite hefur alltaf HIGH eða LOW en hér í kóðanum er notað ! og það þýðir að það er alltaf öfugt við það sem að pin1
2.	void setMotor(int speed, boolean reverse)
3.	{
4.	  analogWrite(enablePin, speed);
5.	  digitalWrite(in1Pin, ! reverse);
6.	  digitalWrite(in2Pin, reverse);
7.	}
i.	L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
+V 8 mótorinn gefur orku til mótoranna
+V 16 fyrir rökfræðina.

8.	Lestu þér til um mismunandi tegundir mótora og horfðu á þessi tvö myndbönd.
Nefndu i hvaða tilfellum (komdu með dæmi) eftirfarandi mótorgerðir væru notaðar og afhverju:
i.	Brushed DC Motor.
Oft notaðir Motorar og þeir nota segul og þetta er notað í tæki og 

ii.	Brushless DC motor.
Þetta er svona virkjakerfi og það er notað til að stjórna hreyfingum.
3 vírar. Spólur blabla
iii.	Stepper motor. 
Snúa í litlum nákvæmum skrefum
Notað I harðdiska sjónauka
“A stepper motor, also known as step motor or stepping motor, is a brushless DC electric motor that divides a full rotation into a number of equal steps.”


[3.3 tinkercad](https://www.tinkercad.com/things/jAiHMecg27m-smooth-migelo-jaiks/editel?sharecode=kNBg4pBnv2qoRkzYoUcz2s-6rxtmS7x4YaKILNvuGKY)