# Instalación

### Requisitos
- Java 17 o superior.
- Un IDE para ejecutar el proyecto.

### Descargar el proyecto
1. Acceder al repositorio: https://github.com/wCardona2003/DI04---Rensisfit.git.
2. En la pestaña **Código** pulsar **Descargar Zip**.
3. Una vez descargado, extraer el proyecto y abrirlo con un IDE.


![Descargar Proyecto](https://github.com/user-attachments/assets/50f1ad1f-6acc-47cb-be31-a66233202151)
> El video muestra como descargar el proyecto desde Github.

# Manual de uso

## Iniciar Sesión 

1. Pulsar el botón **Login**.
2. Introducir _email_ y _contraseña_.
3. Pulsar **Login**  para acceder a la aplicación o de lo contrario pulsar **Cancelar**.

![2025_04_01_15_06_17_mkv_V3](https://github.com/user-attachments/assets/be6dddea-8d18-4837-90a8-ca6660464afa)
> Acceso mediante email y contraseña.

## Interfaz de usuario
Muestra una lista de usuarios, al seleccionar un usuario muestra su nombre, email y los workouts que tiene asignados. Si pulsamos sobre un workout, mostrará una lista de ejercicios y si seleccionamos un ejercicio mostrará los detalles como la descripción.

> [!NOTE]
> Para salir de la aplicación, pulsar al botón **Logout**

![Captura de pantalla 2025-04-01 152609](https://github.com/user-attachments/assets/f315d2b5-23ae-4489-80c9-bddf7c6075ef)

> Interfaz de usuario.

## Workouts

En el panel Workouts, tenemos las opciones de _editar_ o _añadir_ un nuevo workout.

![Captura de pantalla 2025-04-01 183222](https://github.com/user-attachments/assets/deed8ed4-c661-45ba-99f3-8814cb35f0a9)
> Panel de Workouts.

### **1. Editar Workout**

> [!NOTE]
> _Para editar un Workout existente, primero debe seleccionar el Workout a modificar y seguidamente pulsar el botón **Edit**._

![Captura de pantalla 2025-04-01 184147](https://github.com/user-attachments/assets/4dc5952f-18af-405c-b239-1403e72ef4ea)

Para editar un Workout existente debemos hacer lo siguiente:

1. **Name** -> Campo de texto que permite cambiar el nombre.
2. **For Date** -> Calendario desplegable que permite cambiar la fecha.
3. **Exercises List** -> Lista desplegable que permite seleccionar un ejercicio de la lista.  
   - Una vez seleccionado el ejercicio, pulsar el botón _Add_ para añadirlo al workout.
   - Una vez seleccionado el ejercicio, pulsar el botón _Remove_ para eliminarlo del workout.

Con todos los cambios realizados tenemos las siguientes opciones: 

- Botón **Save Workout** : Guarda los cambios realizados.
- Botón **Remove** : Elimina los cambios realizados que no queremos guardar (pendiente de implementar).
- Botón **Delete Workout** : Elimina el Workout.
- Botón **Exit** : Cerrar la ventana sin realizar ningún cambio.

### **2. Añadir un nuevo Workout**

> [!NOTE]
> _Primero debe seleccionar un usuario y seguidamente pulse el botón **Add** para crear uno nuevo o asignar uno existente._

![Captura de pantalla 2025-04-01 185413](https://github.com/user-attachments/assets/7ee1818d-ad4b-4fb3-a961-8e21ffbd6bc1)

Para añadir un nuevo Workout debemos hacer lo siguiente:

1. **Name** -> Campo de texto que permite asignar un nombre.
2. **For Date** -> Calendario desplegable que permite asignar una fecha.
3. **Exercises List** -> Lista desplegable que permite seleccionar un ejercicio de la lista.  
   - Una vez seleccionado el ejercicio, pulsar el botón _Add_ para añadirlo al workout.
   - Una vez seleccionado el ejercicio, pulsar el botón _Remove_ para eliminarlo del workout.
4. **Add existing Workout** -> Botón que abre una ventana emergente con un una lista desplegable con todos los workouts existentes.
   - Una vez seleccionado el workout, pulsar el botón _Add_ para asignarlo al usuario previamente seleccionado.
   - Si no deseas asignar ningún workout, pulsar _**Cancel**_

Con todos los campos completos tenemos las siguientes opciones: 

- Botón **Add existing workout** : Asigna un workout al usuario seleccionado.
- Botón **Save Workout** : Guarda los cambios realizados.
- Botón **Remove** : Elimina los cambios realizados que no queremos guardar(pendiente de implementar).
- Botón **Exit** : Cerrar la ventana sin realizar ningún cambio.

## Exercise

En el panel Exercise Details, tenemos las opciones de editar o eliminar un ejercicio.

![Captura de pantalla 2025-04-01 212919](https://github.com/user-attachments/assets/21f1b410-3cea-431e-bc45-6c74d3e8b370)
> Panel de Exercises.

En el panel tenemos dos opciones: 
- Botón **Edit** : Permite editar la información del ejercicio (pendiente de implementar).
- Botón **Remove** : Elimina un ejercicio (pendiente de implementar).






