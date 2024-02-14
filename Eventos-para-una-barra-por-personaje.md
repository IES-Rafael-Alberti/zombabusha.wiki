E: Energía (Rage en el caso de la Madre, Nerve en el caso del Hijo)
V: Velocidad
A: Área (collider alrededor del personaje)

# Madre
* PRANK E-20 V=0 A=0 (10 seg)
* FALL E+10 V=0 A=0 (30 seg) Sube la energía porque se enfurece al caer, pero te permite escapar ya que pasa medio minuto en el suelo
* COOK E-5 V=0 A=0.5 (20 seg)
* INAREA V=2 (cuando el hijo está en el área -los colliders se tocan- se duplica su velocidad, hasta que el Hijo sale del área)
* NOTINAREA E+5 por cada minuto que pasa (como no lo encuentra sube la furia)
* RAGE V=3 A=2 durante un minuto, luego V=1 A=1 (estado normal)

# Hijo
* PUTPRANK E-5 (30 seg)
* PUTTRAP E-5 (30 seg)
* FALL E-10 V=0 A=2 (10 seg) hace ruido y es más detectable
* HIDE A=0 cuando pasa escondido 30 segundos empieza a bajar E-1 por segundo
* MOMFALL E-10 A=2 (ve a la madre caerse y se ríe) hace ruido y es más detectable
* NOTINAREA E+5 por cada minuto que pasa fuera del área (collider) de la madre
* DANGER Cuando E<10% no puede poner Pranks ni Traps 