# Writeups de retos de ciberseguridad

Writeups de los retos de ciberseguridad de **Proyectos II** de 2º de Ingeniería del Software en la U-TAD (curso 2025-2026), con el profesor Héctor Paredes. Los retos cubren vulnerabilidades web, criptografía y codificación, ingeniería inversa y análisis de tráfico de red. Cada writeup explica el razonamiento seguido y muestra capturas de cada paso.

## Contenido

| # | Writeup | Tema | Herramientas |
| --- | --- | --- | --- |
| 01 | [SQL Injection](writeups/01%20-%20SQL%20Injection%20-%20Jesús,%20Izan%20y%20Mario.pdf) | Inyección SQL en formularios y parámetros de URL | DVWA, Web for Pentester |
| 02 | [XSS](writeups/02%20-%20XSS%20-%20Jesús,%20Izan%20y%20Mario.pdf) | Cross-Site Scripting reflejado y almacenado, evasión de filtros | DVWA, Web for Pentester |
| 03 | [CyberChef](writeups/03%20-%20CyberChef%20-%20Jesús,%20Izan%20y%20Mario.pdf) | Descifrar dos flags con varias codificaciones encadenadas | CyberChef |
| 04 | [Cracking de binarios](writeups/04%20-%20Cracking%20de%20binarios%20-%20Jesús,%20Izan,%20Mario%20y%20John.pdf) | Desempaquetar un ejecutable y sacar su contraseña | `strings`, UPX |
| 05 | [Reversing de números aleatorios](writeups/05%20-%20Reversing%20de%20números%20aleatorios%20-%20Jesús,%20Izan,%20Mario%20y%20John.pdf) | Invertir un generador basado en XOR y desplazamientos de bits | Análisis a mano, operaciones de bits |
| 06 | [Análisis del tráfico de red](writeups/06%20-%20Análisis%20del%20tráfico%20de%20red%20-%20Jesús,%20Izan,%20Mario%20y%20John.pdf) | Reconstruir una flag escondida en paquetes TCP SYN | Wireshark, TShark |

## Resumen de cada reto

### 01 · SQL Injection
- Detectar la vulnerabilidad rompiendo la consulta con una comilla.
- Anular el `WHERE` con condiciones siempre verdaderas (`' OR '1'='1`, `1=1`).
- Esquivar filtros que bloquean los espacios usando comentarios (`/**/`).
- Distinguir una inyección booleana de una basada en `UNION`.

### 02 · XSS
- **XSS reflejado:** *payloads* en la URL para lanzar alertas, leer cookies, cambiar el contenido de la página o redirigir.
- **XSS almacenado:** scripts guardados en la base de datos de un sistema de mensajes, con `<script>` y con `<img onerror>`.
- **Evasión de filtros:**
  - mayúsculas y minúsculas (`<sCRipt>`);
  - etiquetas anidadas (`<scr<script>ipt>`);
  - eventos HTML (`<body onload>`);
  - inyección solo con HTML cuando JavaScript está bloqueado (enlaces maliciosos y una página de *phishing* con SVG).

### 03 · CyberChef
- **Flag 1:** Base64 doble y después un cifrado César.
- **Flag 2:** una cadena partida en trozos con distintas codificaciones (Base64, Base58, hexadecimal, binario, octal y morse).

### 04 · Cracking de binarios
Con `strings` se ve que el binario `crackMe` está comprimido con **UPX**. Se comprueba con `upx -t`, se descomprime con `upx -d` y un nuevo `strings` muestra la contraseña que imprime la flag.

### 05 · Reversing de números aleatorios
El programa genera su número con `n XOR (n << 7)`. Como el desplazamiento deja los 7 bits bajos a cero, esos bits se recuperan directamente. Repitiendo la operación con desplazamientos de 14 y 28 bits se reconstruye el número original, que es la contraseña.

### 06 · Análisis del tráfico de red
Una captura `.pcap` con 22 paquetes SYN sin respuesta (el *three-way handshake* nunca se completa) que llevan datos en Base64. Se decodifica cada fragmento, se ordenan por número de secuencia TCP y se recompone la flag de picoCTF.

## Aviso

Todas las pruebas se hicieron en laboratorios de práctica en máquinas virtuales locales (DVWA y Web for Pentester) o sobre ficheros entregados para el reto, con fines educativos.

## Autores

- **Jesús León Romero Atienza**: [github.com/chiissuu](https://github.com/chiissuu)
- **Izan Cuervo Leiva**, **Mario Viso Quito** y **John Cristian Cuico Gonzales**: coautores
