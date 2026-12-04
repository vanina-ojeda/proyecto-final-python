## 1_ Clonar el repositorio
```
git clone https://github.com/vanina-ojeda/proyecto-final-python.git
cd proyecto-final-python
```

## 2_Crear el entorno virtual
```
python -m venv .venv
```
## 3_Activar el entorno virtual
En Windows (PowerShell):
```
.\.venv\Scripts\Activate.ps1
```
Al instalarse , la terminal muestra (.venv) al inicio de la linea

## 4_Instalar las dependencias 
```
pip install -r requirements.txt
```
## 5_levantar el servidor (backend)
con el entorno activo
```
python main.py
```
la documentacion de la API queda disponible en http://127.0.0.1:800/docs

## 6_levantar la interfaz grafica
en otra terminal con el entorno activo
```
python run_gui.py
```
el  servidor (paso 5) tiene que estar corriendo para que la interfaz funcione


