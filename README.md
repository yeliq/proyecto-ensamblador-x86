# Proyecto Final — Lenguaje Ensamblador (x86 16-bits)

**Materia:** Lenguaje Ensamblador  
**Docente:** Ing. Yolanda Escobar Mancilla  
**Autora:** Jheliane Callisaya Mamani  

## Descripción del Proyecto
Colección de programas desarrollados en lenguaje ensamblador x86 de 16 bits, ensamblados y enlazados con **TASM** y **TLINK** y ejecutados en **DOSBox**, editados desde **Visual Studio Code**.

## Entorno de Desarrollo y Herramientas
* **Editor:** Visual Studio Code (con extensión MASM/TASM)
* **Ensamblador y Enlazador:** `TASM.EXE` y `TLINK.EXE` (ubicados en `C:\TASM\`)
* **Emulador:** DOSBox 0.74-3
* **Control de Versiones:** Git y GitHub

## Estructura del Repositorio
* `suma_digitos.asm` — Lee dos dígitos por teclado, calcula su suma y muestra el resultado en pantalla.
* `par_impar.asm` — Evalúa un número y determina si es par o impar.
* `mayor_dos_numeros.asm` — Compara dos números y muestra cuál es mayor.
* `minuscula_a_mayuscula.asm` — Convierte un carácter de minúscula a mayúscula.
* `README.md` — Documentación general del proyecto y pasos de ejecución.

## Cómo Compilar y Ejecutar en DOSBox
1. Abrir DOSBox y montar la carpeta de herramientas/archivos:
   ```text
   MOUNT C C:\TASM
   C:
   KEYB SP