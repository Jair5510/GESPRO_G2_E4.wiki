# 1. Metadatos
Las primeras líneas definen la codificación del archivo y un bloque de documentación. Esto no afecta la ejecución, pero sirve para identificar autor, fecha y propósito del script.
 
<img width="921" height="31" alt="image" src="https://github.com/user-attachments/assets/35209eed-d959-4680-ac2a-41e7488c497f" />

•	# -*- coding: utf-8 -*-
o	Permite usar acentos, emojis y caracteres especiales
# 2. Importaciones
Se importan dos librerías:
- streamlit: permite crear aplicaciones web interactivas directamente desde Python.
- json: se utiliza para guardar y cargar el estado del tablero en archivos JSON.

<img width="921" height="105" alt="image" src="https://github.com/user-attachments/assets/3344de6e-35bd-413d-81cd-95aa68b38688" />
 
streamlit
-	Es el motor de la página web
-	Convierte código Python en:
-	botones
-	columnas
-	formularios
-	páginas web interactivas
-	as st es solo un alias para escribir menos
json
-	Permite:
-	guardar el tablero en un archivo
-	cargarlo después
-	Se usa para persistencia simple de datos
# 3. Configuración de la Página
st.set_page_config(layout='wide') configura la aplicación para usar todo el ancho del navegador, lo cual es ideal para un tablero Kanban con múltiples columnas.

Le dice a Streamlit:
-	“Usa todo el ancho del navegador”

# 4. Definición de Columnas
La lista COLUMNS define las etapas del flujo Kanban: Backlog, Ready, Ongoing, Deploy y Live. Estas columnas representan el estado de cada tarea.
 
<img width="921" height="90" alt="image" src="https://github.com/user-attachments/assets/d6372a8e-484e-40ab-ab83-25ad1ceb32cb" />

-	Es el flujo de trabajo
-	Cada string es una columna del tablero
-	El orden IMPORTA
-	Se usa para mover tareas izquierda/derecha
Esto es el “mapa” del Kanban.

# 5. Estado de la Aplicación (session_state)
Streamlit no mantiene estado automáticamente entre interacciones. st.session_state se usa para almacenar:

- board: diccionario con las tareas por columna
- next_id: identificador incremental para tareas
- wip_limits: límite de trabajo en progreso por columna
- editing_task: indica si una tarea está siendo editada
- board_loaded: evita cargar múltiples veces un archivo JSON
 
<img width="921" height="87" alt="image" src="https://github.com/user-attachments/assets/94885d30-cc85-475b-be41-f2a1860f4ea0" />

Streamlit no recuerda nada entre clics si no usas esto.
session_state es:
-	una memoria persistente
-	vive mientras la app está abierta
Qué se guarda aquí
-	board

<img width="921" height="135" alt="image" src="https://github.com/user-attachments/assets/8161d486-280a-4ecd-8999-013259d4a9d2" />

-	Cada columna tiene una lista de tareas
-	next_id
-	Contador para dar IDs únicos
-	wip_limits
-	Límite de tareas por columna (WIP)

<img width="921" height="57" alt="image" src="https://github.com/user-attachments/assets/4c7f1667-187a-4b01-bc7e-3c219fd1ee91" />
 
-	Guarda qué tarea se está editando
-	Si es None, no hay edición activa
-	Evita editar varias tareas a la vez
 
<img width="921" height="60" alt="image" src="https://github.com/user-attachments/assets/9bfb90b0-3c00-4701-912e-c2f14082337e" />

-	Evita que el archivo JSON se cargue varias veces
-	Streamlit re-ejecuta el script muchas veces
-	Esto es un candado lógico
# 6. Funciones Principales
-add_task: crea una nueva tarea y la añade al Backlog.
-move_task: mueve una tarea entre columnas respetando los límites WIP.
-delete_task: elimina una tarea.
-save_board: permite descargar el estado del tablero como archivo JSON.
-load_board_once: carga un tablero desde un archivo JSON solo una vez.
## 6.1 Crear una Tarea
 
•	Crea un diccionario con los datos de la tarea
•	La añade SIEMPRE al Backlog
•	Incrementa el ID para la siguiente tarea
## 6.2 Mover Tareas en columnas Kanban
 
-	task: la tarea (diccionario)
-	from_col: columna actual
-	direction: Se define la dirección dependiendo de los inputs:
-	-1 → izquierda
-	+1 → derecha
 
-	Busca la posición actual
-	Calcula la nueva columna
 
-	Evita salirte del tablero
 
-	Aplica regla Kanban WIP
-	Si se excede, bloquea el movimiento
 
-	Quita de una columna
-	Añade a la siguiente
## 6.3 Eliminar Tarea
 
-	Borra la tarea de la columna actual
## 6.4 Guardar Tablero en JSON
 
-	Convierte el estado a JSON
-	Genera un botón de descarga
-	Permite guardar el progreso
## 6.5 Cargar Tablero desde JSON
 
-	Lee archivo JSON
-	Restaura:
-	tareas
-	IDs
-	límites WIP
-	Se ejecuta solo una vez
# 7. Sidebar (Barra Lateral)
La barra lateral contiene:
- Formulario para crear nuevas tareas
- Selectores de color para tarjetas
- Configuración de límites WIP
- Botón para guardar el tablero
- Cargador de archivos para abrir tableros existentes
# 8. Renderizado del Tablero
st.columns crea una columna visual por cada estado Kanban.
Dentro de cada columna se renderizan las tareas como tarjetas HTML personalizadas.
Cada tarjeta incluye botones para mover, editar o eliminar la tarea.
 
-	Crea columnas visuales en pantalla
 
-	Recorre cada estado Kanban
-	Dibuja tarjetas dentro
# 9. Edición de Tareas
Cuando una tarea entra en modo edición, se muestran campos editables debajo de la tarjeta.
El usuario puede guardar cambios o cancelar la edición.
# 10. Flujo General
El usuario interactúa con botones y formularios.
Cada acción modifica el session_state.
Streamlit vuelve a renderizar la interfaz automáticamente, reflejando los cambios.


