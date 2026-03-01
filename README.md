# DAM.0490.RA2.P01 - Videojoc 3D

## 🗂️ Estructura 

```
MP0490.PPS.RA02.P02.Joc2D/
├── src/
│   ├── versio1/thread/          # Implementación usando Thread (herencia)
│   ├── versio2/runnable/        # Implementación usando Runnable (2D)
│   └── versio3/runnable/        # Implementación 3D (Runnable + coordenada Z)
│       ├── domini/
│       │   └── EventJoc.java    # Clase del evento con soporte 3D
│       └── proces/
│           └── FaseJoc.java     # Clase principal (main)
└── bin/                         # Archivos compilados (.class)
```


### EXECUTA PRIMER:
```powershell
javac -d bin src/versio3/runnable/domini/EventJoc.java src/versio3/runnable/proces/FaseJoc.java
```


### EXECUTA TOT:
```powershell
javac -d bin src/versio3/runnable/domini/EventJoc.java src/versio3/runnable/proces/FaseJoc.java; java -cp bin maxi.fernandez.joc3d.FaseJoc
```
 
DAM.0490.RA2.P01.Fernandez.Maxi

