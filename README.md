# CWE-125 Out-of-bounds read

Esta práctica tiene como objetivo demostrar la vulnerabilidad de lectura fuera de los limites. Esta vulnerabilidad permite a los atacantes leer información confidencial o provocar un bloqueo. Una lectura posterior puede causar resultados indefinidos

## Como funciona la vulnerabilidad

* Compilar `programa.c` en Linux con `gcc`
* Al ejecutar el programa este espera que se ingrese una cadena, ingresar una entrada como `AAAA %p %p %p %p %p %p %p`
* En alguna parte de la cadena devuelta deberá poder ver la salida `0x41414141` (AAAA en UNICODE hexadecimal)
* La salida es el punto de referencia, ahora el atacante puede almacenar y leer datos de la pila de memoria.
