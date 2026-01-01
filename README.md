# 🚩 OverTheWire: Bandit Wargame - Journey

**Autor:** ffborgo
**Plataforma:** [OverTheWire Wargames](https://overthewire.org/wargames/bandit/)
**Estado:** Niveles 0 - 9 Completados ✅

Este repositorio documenta mi progreso, aprendizaje y herramientas desarrolladas durante la resolución del wargame **Bandit**. El objetivo es demostrar dominio sobre la línea de comandos de Linux (Bash), SSH y conceptos fundamentales de sistemas.

> **Nota de Seguridad:** Las contraseñas (flags) no se incluyen en este repositorio público para respetar las reglas de la comunidad de OverTheWire

---

## ⚡ Workflow & Automation

Para optimizar el flujo de trabajo y evitar la repetición manual de credenciales, desarrollé un entorno local automatizado utilizando `sshpass` y funciones de Bash.

### 1. Gestión de Secretos
Las contraseñas se almacenan temporalmente en un archivo local (`current_pass`) que está excluido del control de versiones mediante `.gitignore`.

### 2. Bash Functions (Local Environment)
Implementé las siguientes funciones en mi `.bashrc` para automatizar el guardado de claves y el login:
```bash
# Entorno
export BANDIT_DIR="$HOME/Dev/OverTheWire/Bandit"

# Función: nextpass
# Guarda la flag del nivel actual en un archivo seguro localmente.
# Uso: nextpass <flag_copiada>
nextpass() {
    if [ -z "$1" ]; then echo "❌ Falta la clave"; return 1; fi
    echo "$1" > "$BANDIT_DIR/current_pass"
    echo "💾 Clave actualizada localmente."
}

# Función: bandit
# Lee la clave guardada y realiza el login automático mediante sshpass.
# Uso: bandit <numero_nivel>
bandit() {
    if [ ! -f "$BANDIT_DIR/current_pass" ]; then
        echo "❌ No hay clave guardada."; return 1;
    fi
    local pass=$(cat "$BANDIT_DIR/current_pass")
    echo "🚀 Conectando a Bandit Nivel $1..."
    sshpass -p "$pass" ssh bandit$1@bandit.labs.overthewire.org -p 2220
}
```

---

## 📝 Writeups (Niveles 0 - 9)

### Level 0 → 1: SSH Basics

**Objetivo:** Conectarse al puerto no estándar 2220.
**Concepto:** SSH por defecto usa el puerto 22. Se utiliza la flag `-p` para cambiarlo.
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

### Level 1 → 2: Special Filenames (-)

**Objetivo:** Leer un archivo llamado `-`.
**Concepto:** El guion medio suele interpretarse como `stdin` (entrada estándar). Para referenciarlo como archivo, se debe usar la ruta relativa o absoluta.
```bash
cat ./-
```

### Level 2 → 3: Spaces in Filenames

**Objetivo:** Leer un archivo con espacios en el nombre.
**Concepto:** La shell usa espacios para separar argumentos. Se debe usar "escaping" con barra invertida o comillas.
```bash
cat "spaces in this filename"
# o
cat spaces\ in\ this\ filename
```

### Level 3 → 4: Hidden Files

**Objetivo:** Encontrar un archivo oculto en `inhere`.
**Concepto:** En Linux, los archivos que inician con `.` son ocultos. `ls` necesita la flag `-a` (all).
```bash
cd inhere
ls -a
cat ...Hiding-From-You
```

### Level 4 → 5: File Types & Magic Numbers

**Objetivo:** Identificar un archivo ASCII legible entre múltiples archivos de data binaria.
**Concepto:** Las extensiones no definen el tipo de archivo. El comando `file` analiza los "magic numbers" (cabeceras).
```bash
file ./*
# Se identifica que el único texto ASCII es -file07
cat ./-file07
```

### Level 5 → 6: Searching by Size

**Objetivo:** Encontrar un archivo de exactamente 1033 bytes, no ejecutable.
**Concepto:** Uso de `find` para filtrar por propiedades. La unidad `c` indica bytes.
```bash
find . -size 1033c
cat ./maybehere07/.file2
```

### Level 6 → 7: Owners, Groups & Error Redirection

**Objetivo:** Archivo perteneciente al usuario `bandit7`, grupo `bandit6`, de 33 bytes.
**Concepto:** Búsqueda en todo el sistema (`/`). Como usuario regular, buscar en raíz genera muchos errores de "Permission Denied". Se usa `2>/dev/null` para descartar el stderr y ver solo el resultado limpio.
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### Level 7 → 8: Grep Filtering

**Objetivo:** La contraseña está junto a la palabra "millionth" en `data.txt`.
**Concepto:** El archivo es muy grande para usar `cat`. Se usa `grep` con la flag `-w` (word) para buscar la coincidencia exacta.
```bash
grep -w "millionth" data.txt
```

### Level 8 → 9: Unique Lines

**Objetivo:** La contraseña es la única línea que no se repite en `data.txt`.
**Concepto:** `uniq` filtra líneas repetidas, pero solo si son adyacentes. Por eso es necesario usar `sort` primero y conectar la salida con un pipe (`|`).
```bash
sort data.txt | uniq -u
```

### Level 9 → 10: Binary Files & Strings
**Objetivo:** La contraseña está en `data.txt`, un archivo binario difícil de leer, precedida por varios caracteres `=`.
**Concepto:** Los archivos binarios contienen datos no textuales. El comando `strings` extrae secuencias de caracteres "imprimibles" (texto humano) de cualquier archivo.
```bash
strings data.txt | grep "===="
```

### Level 10 → 11: Base64 Decoding

**Objetivo:** El archivo data.txt contiene datos codificados en Base64. Concepto: Base64 es un método de codificación que representa datos binarios usando caracteres ASCII. No es encriptación (no requiere clave). La herramienta base64 permite codificar y decodificar (-d).

```bash
base64 -d data.txt
# O usando pipes:
cat data.txt | base64 -d
```