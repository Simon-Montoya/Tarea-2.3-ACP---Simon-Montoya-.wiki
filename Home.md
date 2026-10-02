# Monitoreo de Nivel de un Tanque con CODESYS y OpenPLC

## 1. Descripción del proyecto

El proyecto consiste en el monitoreo del nivel de líquido de un tanque utilizando tres sensores digitales.

Cada sensor representa una altura diferente:

- `B1`: sensor de nivel bajo.
- `B2`: sensor de nivel ideal.
- `B3`: sensor de nivel alto.

A partir de estas entradas, el sistema determina uno de los siguientes estados:

- Tanque vacío.
- Nivel muy bajo.
- Nivel ideal.
- Nivel muy alto.
- Error en los sensores.

La lógica fue implementada en **CODESYS** utilizando Ladder Diagram y posteriormente replicada en **OpenPLC**.

---

## 2. Entradas y salidas

### Entradas

| Variable | Dirección | Descripción |
|---|---|---|
| B1 | `%IX0.0` | Sensor de nivel bajo |
| B2 | `%IX0.1` | Sensor de nivel ideal |
| B3 | `%IX0.2` | Sensor de nivel alto |

### Salidas

| Variable | Dirección | Descripción |
|---|---|---|
| H1 | `%QX0.0` | Nivel ideal |
| H2 | `%QX0.1` | Nivel muy bajo |
| H4 | `%QX0.2` | Tanque vacío |
| H3 | `%QX0.3` | Nivel muy alto |
| H5 | `%QX0.4` | Error en el sistema |

---

## 3. Tabla de funcionamiento

| B3 | B2 | B1 | Estado | Salida |
|---:|---:|---:|---|---|
| 0 | 0 | 0 | Tanque vacío | H4 |
| 0 | 0 | 1 | Nivel muy bajo | H2 |
| 0 | 1 | 0 | Error | H5 |
| 0 | 1 | 1 | Nivel ideal | H1 |
| 1 | 0 | 0 | Error | H5 |
| 1 | 0 | 1 | Error | H5 |
| 1 | 1 | 0 | Error | H5 |
| 1 | 1 | 1 | Nivel muy alto | H3 |

Las combinaciones inválidas activan `H5`, ya que representan estados físicamente imposibles para los sensores.

---

## 4. Lógica Ladder

La lógica se dividió en cinco Networks.

### Network 1 - Tanque vacío

```text
H4 = NOT B1 AND NOT B2 AND NOT B3
```

```text
 B1       B2       B3
--|/|------|/|------|/|--------( H4 )
```

### Network 2 - Nivel muy bajo

```text
H2 = B1 AND NOT B2 AND NOT B3
```

```text
 B1       B2       B3
--| |------|/|------|/|--------( H2 )
```

### Network 3 - Nivel ideal

```text
H1 = B1 AND B2 AND NOT B3
```

```text
 B1       B2       B3
--| |------| |------|/|--------( H1 )
```

### Network 4 - Nivel muy alto

```text
H3 = B1 AND B2 AND B3
```

```text
 B1       B2       B3
--| |------| |------| |--------( H3 )
```

### Network 5 - Error

```text
H5 = (B2 AND NOT B1) OR (B3 AND NOT B2)
```

```text
       B2       B1
----+--| |------|/|--+
    |               |
    |  B3       B2  |
    +--| |------|/|--+----( H5 )
```

---

## 5. HMI en CODESYS

Se desarrolló una interfaz HMI para representar visualmente el estado del tanque.

La interfaz contiene:

- Representación gráfica del tanque.
- Indicadores de nivel.
- Indicador de error.
- Visualización del líquido según el estado del sistema.

Para mostrar y ocultar las diferentes secciones del líquido se utilizó la propiedad:

```text
State Variables -> Invisible
```

### Sección inferior

```text
NOT (PLC_PRG.H2 OR PLC_PRG.H1 OR PLC_PRG.H3)
```

### Sección intermedia

```text
NOT (PLC_PRG.H1 OR PLC_PRG.H3)
```

### Sección superior

```text
NOT PLC_PRG.H3
```

Los indicadores también fueron asociados directamente a las salidas del PLC.

Ejemplo:

```text
Nivel Ideal:
Invisible = NOT PLC_PRG.H1
```

```text
Error:
Invisible = NOT PLC_PRG.H5
```

De esta manera el HMI cambia automáticamente según el estado de los sensores.

---

## 6. Implementación en OpenPLC

La misma lógica Ladder utilizada en CODESYS fue implementada en OpenPLC.

Se utilizaron las siguientes direcciones:

```text
B1 -> %IX0.0
B2 -> %IX0.1
B3 -> %IX0.2
```

```text
H1 -> %QX0.0
H2 -> %QX0.1
H4 -> %QX0.2
H3 -> %QX0.3
H5 -> %QX0.4
```

Durante las pruebas se detectó un error en el rung de `H3`.

Inicialmente se había configurado:

```text
B1 AND B2 AND B2
```

lo que provocaba que `H3` se activara cuando solo B1 y B2 estaban activos.

La lógica fue corregida a:

```text
B1 AND B2 AND B3
```

Después de la corrección, OpenPLC presentó el comportamiento esperado.

---

## 7. Pruebas y conclusiones

Se probaron las diferentes combinaciones de sensores para verificar el funcionamiento de la lógica.

Ejemplos:

```text
B1 = 0
B2 = 0
B3 = 0
Resultado: H4 = Tanque vacío
```

```text
B1 = 1
B2 = 0
B3 = 0
Resultado: H2 = Nivel muy bajo
```

```text
B1 = 1
B2 = 1
B3 = 0
Resultado: H1 = Nivel ideal
```

```text
B1 = 1
B2 = 1
B3 = 1
Resultado: H3 = Nivel muy alto
```

Las combinaciones incorrectas activan:

```text
H5 = Error
```

El proyecto permitió implementar un sistema sencillo de monitoreo de nivel utilizando lógica combinacional Ladder.

CODESYS permitió desarrollar y simular la lógica junto con el HMI, mientras que OpenPLC permitió replicar el funcionamiento utilizando entradas y salidas digitales.

La lógica de detección de errores también permite identificar combinaciones de sensores que no son físicamente coherentes.

---

## Evidencias

Agregar en esta sección las capturas del proyecto.

```markdown
### Ladder en CODESYS
<img width="1397" height="737" alt="Screenshot 2026-10-01 212831" src="https://github.com/user-attachments/assets/68f56166-8207-44c0-81ba-aef787e8400c" />

### HMI

<img width="572" height="822" alt="Screenshot 2026-10-01 212911" src="https://github.com/user-attachments/assets/3fab08b1-2d9e-4b29-9ef6-659835074155" />
 src="https://github.com/user-attachments/assets/8318a0ba-ac0f-484c-9cec-c0e91e522408" />

### Ladder en OpenPLC

<img width="1466" height="535" alt="Screenshot 2026-10-01 212934" src="https://github.com/user-attachments/assets/e1c60066-16f6-43ed-b21e-d93747d3f06c" />
<img width="1562" height="906" alt="Screenshot 2026-10-01 213001" src="https://github.com/user-attachments/assets/ab025c10-c6d4-40f9-a372-6b47267fe697" />
<img width="1588" height="938" alt="Screenshot 2026-10-01 213011" src="https://github.com/user-attachments/assets/9554e838-0a20-4563-b264-e5f8e623cb42" />


### Video demonstrativo

https://youtube.com/shorts/LroLp4Uufow


