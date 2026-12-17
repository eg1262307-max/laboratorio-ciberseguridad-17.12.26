# laboratorio-ciberseguridad-17.12.26
trabajo donde demostramos por medio de capturas diferentes pruebas que refuerzan la seguridad en un VM de prueba 
# Reporte Técnico: Mi Primer Laboratorio Seguro

## 1. Configuración de Red en VirtualBox
<img width="1357" height="715" alt="captura de pantalla de la VM con detalles " src="https://github.com/user-attachments/assets/77726acf-14d6-4b89-ad14-b27308e2ff09" />

Explicación: Se configuró el adaptador en modo NAT para aislar la máquina virtual esto nos permite entre tantas cosas poder acceder a la instalacion de diferentes actualizaciones que cubriran parches sobre el sistema en materia de seguridad ...

## 2.Capa Windows: Usuarios y Actualizaciones
<img width="1366" height="643" alt="imagen USUARIO SEGURO Y ESTANDAR" src="https://github.com/user-attachments/assets/2f7ef0d8-00f0-4be1-a38f-227e33cbf24c" />


Explicación: creamos un usuario seguro donde el mismo tendra distintos privilegios y en menor escala para evitar el error humano y tecnico de "dar mas permisos de los necesarios" mientras que con el administrador tendremos mas libertades y privilegios para tareas de mayor escala y sensibilidad                                            Con el comando `ls -l` se verifican los permisos restringidos...

## 3. Gestión de Parches y Actualizaciones
<img width="1366" height="643" alt="captura de pantalla de archivo creado para divisar sus permisosVirtualBox_LAB-UBUNTU_17_12_2026_00_39_51" src="https://github.com/user-attachments/assets/6e621fe1-e57e-403b-b36b-5fb89d44a2ef" />
<img width="886" height="417" alt="image" src="https://github.com/user-attachments/assets/3e874f6b-e678-4267-ad1a-ab5584f66802" />


*Explicación:* 
-Con el comando `ls -l` se verifican los permisos restringidos...
-Se ejecutó `sudo apt update` para consultar los repositorios...
aqui tenemos una mejor vision de lo antes mencionado dado a que como usuario estandar si podemos ejecutal sl -l pero no podemos ejecutar sudo apt update por cuestiones de permisos , para sudo apt update usamos el usuario administrador 

## 4. Snapshot Inicial
<img width="1363" height="719" alt="sneatshops de vm Clean Install - Hardening applied Captura de pantalla 2026-12-17 004350" src="https://github.com/user-attachments/assets/992e914f-67fd-4149-b6a0-db39a81c0165" />

Explicación: Se generó la instantánea de tipo snapshots "Clean Install - Hardening applied" como punto de restauración en virtual vox para la maquina virtual en casos de donde se necesite volver al punto de retorno ...
