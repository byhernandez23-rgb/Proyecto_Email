# Proyecto_Email
Automatizar el proceso de envío de email para agencias internas.


📌 1. Objetivo del Proyecto
Automatizar el proceso envió de Email, a agencias internas, para la entrega el Layout con las cuentas de las remesas asignadas cada lunes y jueves, y realizar los accionamientos de envío de Email.
________________________________________
📂 2. Dataset
El dataset contiene información estructurada con las siguientes variables:
•	Cuenta
•	Bucket
•	Remesa
•	F_Actualización
•	Email
•	Cartera
•	Referencias Bancarias
________________________________________
🧹 3. Proceso de Automatización.
Se realizaron las siguientes Automatizaciones:
•	Conexión a la Base de Datos
•	Impresión de cifras control
•	Ejecución del SP (Store Procedure).
•	Creación del Layout a enviar
•	Creación del Email
________________________________________

4. Estructura del Codigo
El proyecto contiene 3 modulos:
________________________________________
🔹 Modulo 1 – Conexión a la Base de Datos
Diseñada para conexión estable a la base de datos usando sqlalchemy .
<img width="823" height="563" alt="image" src="https://github.com/user-attachments/assets/a4cc9e47-f8d7-426a-b4da-f0d0bee043e1" />

 
________________________________________
🔹 Modulo 2 – Main.
Enfoque en la ejecución principal:

•	Bienvenida.

<img width="716" height="67" alt="image" src="https://github.com/user-attachments/assets/c1a0dc27-efb6-40d7-ba24-7eaafb68819e" />
 
•	Solicitamos los datos para ejecutar el SP.
<img width="767" height="148" alt="image" src="https://github.com/user-attachments/assets/13bfee61-7bdf-4c7c-bbfe-0cf88fb6831c" />

 •	Realizamos una validación minina de datos para que los datos que se ingresen sean solo números.
<img width="852" height="117" alt="image" src="https://github.com/user-attachments/assets/b99830b3-8f67-436e-8383-3b03f5d8536c" />

•	Posteriormente imprimimos las cifras control para que el usuario confirme si son correctos y si se puede ejecutar el SP.
<img width="921" height="535" alt="image" src="https://github.com/user-attachments/assets/1fd1f48d-4aed-4e06-9fd2-63f39a7e79b6" />
 
<img width="921" height="448" alt="image" src="https://github.com/user-attachments/assets/f1fd6a7c-8bf6-45b8-b120-952474b9a2ff" />

•	Se ejecuta el SP si el usuario indica que son correctas las cifras.
<img width="921" height="601" alt="image" src="https://github.com/user-attachments/assets/cf5bae1c-593a-4415-9ce1-b4b4f2fa3062" />

 	De lo contrario se termina el proceso.


🔹 Modulo 3 – Creación del Email.

<img width="991" height="388" alt="image" src="https://github.com/user-attachments/assets/8b2860f5-7ec7-42dc-bab6-f0eb88fd4770" />
	 

Usuario ingresa datos

        ↓
Consulta SQL
        
        ↓
Agrupado y total
        
        ↓
Usuario valida cifras
     
     ↓         ↓
   SI           NO
   
   ↓            ↓

Ejecuta SP   Termina programa



Esto nos ahorra hasta el 50% del tiempo de ejecución del proceso manual.
________________________________________
👤 Autor
Miguel Ángel Hernández
Data Analyst | Business Intelligence 


Miguel Ángel Hernández
Data Analyst | Business Intelligence 
