# Pipeline de Análisis — Heart Disease Dataset
Análisis exploratorio del dataset cardiovascular de la UCI.
El pipeline carga, limpia y analiza 303 registros clínicos
para explorar patrones asociados a enfermedades cardíacas.
## Autor
Lizeth Estefania Moreno Gómez
Instituto de Analítica y Negocios — Lima, Perú
Curso 1: Git & GitHub para Data Science
## Instalación
pip install ucimlrepo pandas matplotlib seaborn
## Ejecución
Abrir y ejecutar el notebook main.ipynb en orden.
## Estructura del proyecto
data/ Datos generados por el notebook (ignorados por Git)
outputs/ Figuras y resúmenes generados (ignorados por Git)
main.ipynb Notebook principal del pipeline
README.md Descripción del proyecto
.gitignore Archivos excluidos del control de versiones
En la Fase 2 se usó ‘git reset HEAD~1‘ para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.
Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.
Luego:
git add README.md
git commit -m "docs: documentar correccion de historial en README"

## Historial de la Fase 1
918beb2 (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
c727a56 feat: limpieza de valores invalidos y duplicados
5f7a53c feat: inspeccion inicial del dataset
7ab2434 feat: cargar dataset cardiovascular desde UCI
b9ed134 chore: agregar notebook principal del pipeline
cb699c0 chore: inicializar estructura del proyecto

## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.

## Decisiones del historial
En la Fase 2 se usó ‘git reset HEAD~1‘ para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.
Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.

- Rama visualizaciones: boxplot de colesterol agregado.
- Rama estadisticas: resumen por grupo de edad agregado.

## Historial final del proyecto
* ce4e18c (HEAD -> main) merge: integrar visualizaciones y estadisticas en main
* f22231a (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
* 9db1127 feat: agregar boxplot de colesterol por condicion
* 00f8753 docs: documentar correccion de historial en README
* 305edc2 docs: agregar resultado clave del EDA en README
* 7031c78 docs: registrar historial de fase 1 en README
* 918beb2 feat: analisis exploratorio con tres visualizaciones
* c727a56 feat: limpieza de valores invalidos y duplicados
* 5f7a53c feat: inspeccion inicial del dataset
* 7ab2434 feat: cargar dataset cardiovascular desde UCI
* b9ed134 chore: agregar notebook principal del pipeline
* cb699c0 chore: inicializar estructura del proyecto
