E: Energía (Rage en el caso de la Madre, Nerve en el caso del Hijo)
V: Velocidad
A: Área (collider alrededor del personaje)

# Madre
Valores iniciales: E=50 V=1 A=1
* PRANK E-20 V=0 A=0 (10 seg) Se ríe y se apacigua
* FALL E+10 V=0 A=0 (30 seg) Sube la energía porque se enfurece al caer, pero te permite resguardarte ya que pasa medio minuto en el suelo
* COOK E-5 V=0 A=0.5 (20 seg) Atiende la cocina y baja el rango de vigilancia
* WC E-15 V=0 A=0.25 (20 seg) Come un cerebro en mal estado, va al baño y baja el rango de vigilancia
* INAREA V=2 Cuando el hijo está en el área -los colliders de ambos se tocan- se duplica su velocidad, dura hasta que el Hijo sale del área
* NOTINAREA E+5 por cada minuto que pasa (como no lo encuentra sube la furia)
* RAGE V=3 A=2 durante un minuto, luego V=1 A=1 (estado normal)

# Hijo
Valores iniciales: E=100 V=1 A=1
* PUTPRANK E-5 (30 seg) Con el esfuerzo de colocarlas aumentan los nervios y pierde energía
* PUTTRAP E-10 (30 seg) Con el esfuerzo de colocarlas aumentan los nervios y pierde energía
* FALL E-10 V=0 A=2 (10 seg) hace ruido y es más detectable
* HIDE A=0 cuando pasa escondido 30 segundos empieza a bajar E-1 por segundo
* MOMFALL E-10 A=2 Escucha a la madre caerse y se ríe, hace ruido y es más detectable
* NOTINAREA E+5 por cada minuto que pasa fuera del área (collider) de la madre
* DANGER Cuando E<10% no puede poner Pranks ni Traps 