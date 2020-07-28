Esta es una seccion para agregar tutoriales sobre las tecnologias que estamos utilizando para desarrollar el proyecto

## Lista de tutoriales

1. Instalacion y configuracion de entorno
    * [Instalacion de WSL](#instalacion-AWS)
    * [Integracion con VSCode](#integracion-VS)
    * [Instalacion de dependencias de desarrollo](#instalacion-dependencias)
2. [Hola mundo en REACT](#hola-REACT)
    

---

<a name="instalacion-AWS"/>

## Instalacion de WSL

Pasos a seguir:

1. **Activar la caracteristica de WSL(windows subsystem linux)**

Nos vamos a *Panel de control* -> *Programas* -> *Activar o Desactivar las caracteristicas de windows* y activamos la casilla

![Habilitar wsl](https://i.imgur.com/KrtCEs1.png "Habilitar wsl")
 

2. **Desde la *microsof store* buscamos linux y veremos las distintas distribuciones de linux que tenemos disponibles**

Para este ejemplo instalaremos ubuntu 20.04, podriamos utilizar cualquier otra distro que conozcamos

![ubuntu 20.04](https://i.imgur.com/Ili9lAP.png1)


3. **Tambien descargaremos la *windows terminal* para poder interactuar con nuestro sub-sistema**

![windows terminal](https://i.imgur.com/jwL76jf.png)


4. **Una vez descargado nuestro ubuntu, nos pedira una configuracion basica**
    - Abrimos ubuntu desde el buscador (icono de windows)

    ![busqueda](https://i.imgur.com/ofHmwVH.png)

    - Nos dira que se esta instalando, esperamos...
    - Ingresamos un nombre de usuario
    - Ingresamos una contraseña *recuerda que no se mostrara los asteriscos clasicos

    ![usuario/contraseña](https://i.imgur.com/lEfrEgw.png)

    - Confirmamos la contraseña y listo! si aparece la linea en verde ya estamos ready

    ![confirmacion](https://i.imgur.com/jsXzZrW.png)

5. Integracion con windows
    - abrimos la windows terminal desde el buscador
    - damos al click en la flechita hacia abajo, alli podremos ver todas las terminales que tenemos disponibles, escogemos la de ubuntu

    ![terminales](https://i.imgur.com/4w9Dlgj.png)

    - si nos fijamos en la ruta tenemos ejemplo@DESKTOP-N4CR5RD:/mnt/c/Users/bodegon$
    *ejemplo@DESKTOP-N4CR5RD:* es nuestro usuario en linux
    */mnt/c/Users/bodegon$:* es la ruta de nuestro usuario en windows
    
    - asi que haremos los siguientes comandos

    ```
    cd Desktop
    mkdir TallerSoftware
    ```

    - Si nos fijamos esta carpeta tambien ha sido creada en nuestro escritorio

    ![desktop](https://i.imgur.com/3R0xJvc.png)

Con esto ya podemos interactuar desde linux, aqui podremos instalar node y npm que nos servirá para el desarrollo de nuestro proyecto
    




---

<a name="integracion-VS"/>


## Integracion con VSCode

Para esto descargaremos un plugin de VSCode 

- **Remote - WSL**

![Descargar-Plugin](https://i.imgur.com/Q9E98Ur.png)

- Iremos a nuestra terminal y crearemos un proyecto de prueba con los siguientes comandos

```
cd Desktop
mkdir proyectoPrueba
cd ProyectoPrueba
```

![proyectoPrueba](https://i.imgur.com/te8sHi1.png)

- Ahora ejecutaremos el siguiente comando para abrir nuestro proyecto en vsCode desde linux, al ejecutarlo por primera vez se descargaran dependencias y luego se abrira una ventana de vscode con nuestro proyecto

```
code .
```

![code](https://i.imgur.com/Nor37DU.png)

- Comprobaremos de que estamos desde linux fijandonos en la parte inferior de vscode

![comprobacion](https://i.imgur.com/PAuTveU.png)

---

<a name="instalacion-dependencias"/>

## Instalacion de dependencias de desarrollo



---

<a name="hola-REACT"/>

## Hola mundo en REACT


---