# Quadrature Ring Oscillator

Quadrature Ring Oscillator is a circuit that generates two square wave signals with a 90-degree phase difference. It is commonly used in applications such as clock generation, signal processing, and communication systems.


# Parameters

**Corner:**
- **TT_TT_TV:** Corner TT, Temperatura:25°, Voltaje:1.8V
- **FF_HT_LV:** Corner FF, Temperatura:100°, Voltaje:1.62V
- **FF_LT_HV:** Corner FF, Temperatura:0°, Voltaje:1.98V
- **SS_HT_LV:** Corner SS, Temperatura:100°, Voltaje:1.62V
- **SS_LT_HV:** Corner SS, Temperatura:0°, Voltaje:1.98V

| Parametro         | Min.  | Typ   | Max   | Meas  | Unidades | 
| :---              | :---  | :---  | :---  | :---  | :--- |
| Frecuencia        | 50    | 100   | 200   |       | MHz |
| Ciclo de trabajo  | 48    | 50    | 52    |       |% |
| Trise             | 50p   | 45p   | 40p   |       |s |
| Tfall             | 50p   | 45p   | 40p   |       |s |
| Trise/Tfall       | 0.9   | 1     | 1.1   |       |NA |
| Fase              | 88    | 90    | 92    |       |Grado de desfase |

## PCB - Breakout Board


<table>
  <tr>
    <th align="center">Schematic Render</th>
    <th align="center">PCB 3D Render</th>
    <th align="center">Top Copper</th>
  </tr>
  <tr>
    <td align="center">
      <img src="BreakoutBoard/exports/PCB_schematic.png" width="280" alt="KiCad schematic">
    </td>
    <td align="center">
      <img src="BreakoutBoard/exports/PCB_3D.png" width="280" alt="KiCad PCB 3D render">
    </td>
    <td align="center">
      <img src="BreakoutBoard/exports/PCB_top.svg" width="280" alt="Top copper routing">
    </td>
  </tr>
</table>

## Directory structure
```
├── design
│   ├── KicadLib
│   ├── Output_Diff
│   │   ├── exports
│   │   │   ├── Output_Diff_3D.png
│   │   │   ├── Output_Diff_schematic.pdf
│   │   ├── Output_Diff.kicad_pcb
│   │   ├── Output_Diff.kicad_pro
│   │   ├── Output_Diff.kicad_sch
│   ├── Output_SE
│   │   ├── exports
│   │   │   ├── Output_SE_3D.png
│   │   │   ├── Output_SE_schematic.pdf
│   │   ├── Output_SE.kicad_pcb
│   │   ├── Output_SE.kicad_pro
│   │   ├── Output_SE.kicad_sch
│   └── Xport.py
├── doc
├── README.md
└── src


```
- `Output_SE.kicad_sch` / `.kicad_pcb` / `.kicad_pro` — KiCad design for single-ended output
- `Output_Diff.kicad_sch` / `.kicad_pcb` / `.kicad_pro` — KiCad design for differential output
- `Xport.py` — Python script for exporting KiCad files to images and PDFs



## Credit
Built as coursework with 
- [Das Reyes (DasReyxr)](https://github.com/DasReyxr) 
- [Kevin Lara (Gyonyu)](https://github.com/Gyonyu) 
- [Iker Garcia (IKGB105)](https://github.com/IKGB105)


## Template
```
mkdir code design doc scripts sim src
```

```
tree >> README.md
```
