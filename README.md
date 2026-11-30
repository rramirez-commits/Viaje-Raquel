# Viaje-Raquel
Voy a organizar mi viaje a Roma.
## P5.1 Viaje a Roma

Nombre: Raquel Ramirez Chavez

Gmail: rramirez@elpuig.xeill.net

Asignatura: SMX 0228 Aplicacions web

Destino: Roma, Italia

Presupuesto inicial: 1500€

# Fase 1: El correo
## 1. Herramientas de Google
Google tiene diferentes aplicaciones que permiten organizar información, comunicarse y trabajar desde Internet.
Eso pasa porque GitHub está mostrando el código como texto normal en vez de convertirlo en una tabla.

| Herramienta     | Para qué sirve                                                 | Quién la utiliza                      |
| --------------- | -------------------------------------------------------------- | ------------------------------------- |
| Gmail           | Enviar y recibir correos, organizar mensajes y crear filtros.  | Estudiantes, trabajadores y empresas. |
| Google Drive    | Guardar documentos y compartir archivos por Internet.          | Estudiantes y empresas.               |
| Google Maps     | Buscar lugares, consultar direcciones y planificar recorridos. | Viajeros y cualquier persona.         |
| Google Calendar | Organizar fechas, actividades y poner avisos.                  | Estudiantes y trabajadores.           |
| Google Sheets   | Crear tablas, hacer operaciones y controlar gastos.            | Empresas y particulares.              |
| Google Meet     | Realizar videollamadas y reuniones online.                     | Profesores, alumnos y empresas.       |
## 2. Diferencias entre IMAP y POP3
IMAP y POP3 son sistemas para recibir correos electrónicos.
- **IMAP:** permite consultar los correos desde varios dispositivos y los mantiene sincronizados.
- **POP3:** descarga los correos en un dispositivo y puede eliminarlos del servidor.
- **Diferencia:** IMAP sincroniza los mensajes y POP3 los descarga.
- **Puertos:** IMAP 993 y POP3 995.
## 3. Institut etiqueta verde
<img width="1440" height="745" alt="Captura de Pantalla 2026-11-29 a las 17 48 21" src="https://github.com/user-attachments/assets/838773f3-3962-4a4b-9555-b943a9fe4992" />

## 4. Cinco filtros

| # | Criterio | Acción |
|---|---|---|
| 1 | Contiene `puig` | Aplicar la etiqueta **institut** |
| 2 | Contiene `publicitat` | Saltar Recibidos y categorizar como **Promociones** |
| 3 | De `rusben@elpuig.xeill.net` | Marcar como **importante** |
| 4 | De `caridadcastillo@elpuig.xeill.net` | Marcar como **importante** |
| 5 | De `nirache@elpuig.xeill.net` | **Destacar** |

Contiene Puig:
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 28 58" src="https://github.com/user-attachments/assets/1fe065f2-06b1-41ec-b1e8-364124bad6fb" />
Contiene Publicidad:
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 31 20" src="https://github.com/user-attachments/assets/7ff4baab-4196-4f72-b3d5-ded8a900d102" />
De rusben@elpuig.xeill.net:
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 34 49" src="https://github.com/user-attachments/assets/6df09413-0497-4e84-bfe6-2345168a2fe1" />
De caridadcastillo@elpuig.xeill.net:
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 36 50" src="https://github.com/user-attachments/assets/f4ba6d8d-a1b7-4c0a-bdd3-8f648e9f408f" />
De nirache@elpuig.xeill.net
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 38 17" src="https://github.com/user-attachments/assets/86786a9a-87e8-4888-868a-986911c1eb0c" />

## 5. Respuesta automática de vacaciones
Mensaje: **"Estoy de vacaciones"**
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 42 44" src="https://github.com/user-attachments/assets/e558f2b3-0399-4ae7-ab6f-e822146006ef" />
<img width="1440" height="781" alt="Captura de Pantalla 2026-11-30 a las 15 04 09" src="https://github.com/user-attachments/assets/66068850-b454-43e0-bdec-0145ab91a6ca" />

# Fase 2: Comprobar el acceso
## 1. Comprobar el acceso IMAP
Para comprobar el funcionamiento de IMAP, hay que entrar en la configuración de Gmail y revisar las opciones relacionadas con el acceso al correo.
IMAP permite que los mensajes estén sincronizados entre diferentes dispositivos.
En Gmail se puede consultar desde:
**Configuración → Ver todos los ajustes → Reenvío y correo POP/IMAP.**
En las versiones actuales de Gmail, IMAP está disponible automáticamente.
<img width="1438" height="812" alt="Captura de Pantalla 2026-11-29 a las 18 49 20" src="https://github.com/user-attachments/assets/e15b0012-dee2-43d8-8531-531dcce582fd" />
Parámetros de cada servicio (Gmail/Google Workspace):
| Servicio | Servidor | Puerto | Seguridad | ¿Requiere autenticación? |
|---|---|---|---|---|
| IMAP (recibir) | `imap.gmail.com` | 993 | SSL/TLS | Sí (correo completo más contraseña o contraseña de aplicación). |
| POP3 (recibir) | `pop.gmail.com` | 995 | SSL/TLS | Sí. |
| SMTP (enviar) | `smtp.gmail.com` | 465 / 587 | SSL / STARTTLS | Sí. |

## 2.3. Prueba entre dos cuentas 
Para comprobar que el correo funciona correctamente, se pueden realizar pruebas entre dos cuentas diferentes.

Las pruebas que se deben realizar son:

Enviar un correo desde una cuenta a otra.

Comprobar que el mensaje llega correctamente.

Responder al correo recibido.

Revisar que la respuesta aparece en la conversación.

Comprobar si los filtros y las etiquetas funcionan.

**Pruebas:**
<img width="1440" height="781" alt="Captura de Pantalla 2026-11-30 a las 14 59 43" src="https://github.com/user-attachments/assets/a9a44ea0-1b40-415a-8876-f7a11385e771" />
Prueba de mi respuesta automática:
<img width="1920" height="1080" alt="Captura de pantalla 2026-11-29 213427 (1)" src="https://github.com/user-attachments/assets/912772d2-e2cf-495e-80fe-a904745c661d" />

**Respuesta automatica:**
<img width="1440" height="781" alt="Captura de Pantalla 2026-11-30 a las 15 10 53" src="https://github.com/user-attachments/assets/8886f039-93ad-48ff-a30f-d2333778e193" />

<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 59 03" src="https://github.com/user-attachments/assets/e41129f5-066b-4a55-83b8-57c242b09c08" />


## 4. Original de un mensaje: SPF, DKIM y DMARC
Son tres sistemas de seguridad que ayudan a comprobar que los correos electrónicos son auténticos.
<img width="1440" height="502" alt="Captura de Pantalla 2026-11-30 a las 15 24 12" src="https://github.com/user-attachments/assets/1a0126a6-93ec-4b09-96cb-52fd76359f16" />

| Sistema | Función |  
|---|---|
| SPF | PASS con la IP 54.240.4.4 |
| DKIM | PASS con el dominio amazonses.com |
| DMARC | FAIL |

**¿Por qué falla DMARC si SPF y DKIM pasan?**

El correo lo envía Moodle mediante Amazon SES. SPF y DKIM utilizan el dominio de Amazon (`amazonses.com`), pero el remitente es `noreply@newmoodle.elpuig.xeill.net`. Como los dominios no coinciden, DMARC falla, aunque el correo llega igualmente.


## 5. Lista de comprobaciones del correo
| Nº | Prueba | Resultado esperado |
|---|---|---|
| 1 | Crear la etiqueta Institut | La etiqueta aparece en Gmail. |
| 2 | Configurar el primer filtro puig | Los correos se clasifican correctamente. |
| 3 | Configurar el segundo filtro contiene publicidad | Los mensajes se marcan con la etiqueta. |
| 4 | Configurar el tercer filtro un correo de rusben@elpuig.xeill.net | Se aplica la etiqueta correspondiente. |
| 5 | Configurar el cuarto filtro un correo de caridadcastillo@elpuig.xeill.net | Los mensajes aparecen destacados. |
| 6 | Configurar el quinto filtro un correo de nirache@elpuig.xeill.net | La publicidad se organiza automáticamente. |
| 7 | Activar respuesta automática | Gmail muestra el aviso de vacaciones. |
| 8 | Enviar un correo | El destinatario recibe el mensaje. |
| 9 | Responder un correo | La respuesta llega correctamente. |
| 10 | Comprobar IMAP | El acceso está disponible. |
| 11 | Revisar SPF | Se muestra el resultado de la comprobación. |
| 12 | Revisar DKIM y DMARC | Se muestran sus resultados. |

Correo nirache@elpuig.xeill.net:
<img width="1440" height="781" alt="Captura de Pantalla 2026-11-30 a las 15 10 53" src="https://github.com/user-attachments/assets/528fc63b-7e55-4796-ac32-953d093f5d3e" />

Correo rusben@elpuig.xeill.net:
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 02 32" src="https://github.com/user-attachments/assets/e8f8dbdb-5e38-441a-b3c4-a85f2110f851" />


Correo caridadcastillo@elpuig.xeill.net:
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 07 32" src="https://github.com/user-attachments/assets/e72c3591-dbac-452e-ae17-6ef094aaee73" />



# Fase 3: El viaje
## 1. Planificación de la ruta con Google Maps
[**Mapa del viaje**
](https://maps.app.goo.gl/HmaWjUyQZEjwnQ4e8)

He elegido Roma, la capital de Italia, porque tiene muchos monumentos y lugares turísticos. El viaje durará siete días y visitaré la ciudad andando y en transporte público.

| Día | Lugar y actividades | Transporte |
|---|---|---|
| Día 1 | Llegada a Roma, traslado al hotel y descanso. | Avión y transporte público. |
| Día 2 | Visita al Coliseo, Foro Romano y Palatino. | A pie. |
| Día 3 | Fontana di Trevi, Panteón y Piazza Navona. | A pie. |
| Día 4 | Visita al Vaticano y la plaza de San Pedro. | Metro y a pie. |
| Día 5 | Plaza de España y jardines de Villa Borghese. | Metro y a pie. |
| Día 6 | Barrio de Trastevere y paseo por sus calles. | A pie. |
| Día 7 | Últimas visitas, comida y regreso a casa. | Transporte público y avión. |

**Hotel**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 10 44" src="https://github.com/user-attachments/assets/06e3c23b-02ed-43b7-a31f-208e9d644b57" />


**Coliseo Romano y Foro Romano**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 15 45" src="https://github.com/user-attachments/assets/bcd80ba6-407e-4502-a4ea-2a79b5d7c3f0" />


**Centro histórico**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 17 02" src="https://github.com/user-attachments/assets/265b4660-25af-4610-8beb-4411957bf70d" />


**Ciudad del Vaticano**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 18 50" src="https://github.com/user-attachments/assets/8839c0de-3815-4c3c-b8ff-cbaa1c1ae5db" />



**Plaza de España y Villa Borghese**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 22 30" src="https://github.com/user-attachments/assets/d64419b3-7c62-4e74-8a79-ab6cec4626ab" />


**Trastevere**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 23 31" src="https://github.com/user-attachments/assets/5d0cd74a-9d4d-4f9a-b48c-45357352cb6b" />


**Regreso**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 22 24 34" src="https://github.com/user-attachments/assets/a2a881b1-27ed-432a-83d6-951cc17cf160" />


**Enlace al mapa de Google Maps:ABRIR MAPA DEL VIAJE A ROMAPendiente de crear el mapa y añadir el enlace.**

## 2. Presupuesto en Google Sheets
Para organizar los gastos del viaje he preparado un presupuesto inicial de 1.500 €.

[**Carpeta Drive**
](https://drive.google.com/drive/folders/1gvgawgLxUOvMYRBwfINQaVvgY3kJo7nL?usp=sharing)

| Concepto | Importe |
|---|---:|
| Presupuesto inicial | 1.500 € |
| Vuelo y hotel | 309 € |
| Comida y compras | 200 € |
| **Dinero restante** | **991 €** |


## Vuelo y hotel
El passaje del vuelo y hotel lo he buscado aquí: https://www.logitravel.com/
<img width="1920" height="1080" alt="Captura desde 2026-11-12 12-11-01" src="https://github.com/user-attachments/assets/f5eddf77-078d-4549-8c0e-06cfd7ed13a5" />
<img width="1920" height="1080" alt="Captura desde 2026-11-12 12-11-10" src="https://github.com/user-attachments/assets/fb806853-7e14-4186-baec-b488c9258ce6" />

**Fórmulas:**
Para calcular automáticamente los gastos se pueden utilizar estas fórmulas:

=SUMA(B2:B10) para sumar los precios.

=SUMAR.SI(A2:A10;"Comida";B2:B10) para sumar los gastos de una categoría.

=SI(B12<=1500;"Dentro del presupuesto";"Presupuesto superado") para comprobar si se supera el dinero disponible.

[**Hoja de cálculo**](https://docs.google.com/spreadsheets/d/1CzTy910e-fsIUFsoelMJD8f03vg_NMhnUoqCGJVgzWQ/edit?usp=sharing)

<img width="1440" height="416" alt="Captura de Pantalla 2026-11-30 a las 20 14 49" src="https://github.com/user-attachments/assets/d7b3ec84-7bf4-489f-86a0-9de55174e186" />


## 3. Compartir los documentos con Google Drive

Google Drive permite guardar documentos y decidir quién puede consultarlos o modificarlos.

Para este trabajo utilizaré una carpeta llamada RA5 - Viaje a Roma, donde guardaré los documentos relacionados con el viaje.

Los permisos disponibles son:

| Permiso | Qué permite hacer |
|---|---|
| Lector | Consultar los documentos. |
| Comentador | Consultar y añadir comentarios. |
| Editor | Modificar el contenido. |

**Diferencia entre compartir con cualquier persona y compartir con personas concretas**
Cualquier persona con el enlace: permite acceder a los documentos a las personas que tengan el enlace, según los permisos establecidos.

Personas concretas: solamente pueden acceder las cuentas de correo que hayan sido añadidas.

Para los documentos del trabajo es preferible utilizar personas concretas, porque así se controla mejor quién puede consultar la información.

Permisos:
<img width="1440" height="676" alt="Captura de Pantalla 2026-11-30 a las 20 33 23" src="https://github.com/user-attachments/assets/6bce20d4-532e-4450-bbd5-448b285f4e2c" />

# 4. Crear un calendario en Google Calendar

He preparado un calendario para organizar todas las actividades de mi viaje a Roma.

El calendario se llamará:

CALENDARI_RAQUEL_RAMIREZ_CHAVEZ

En él añadiré los eventos de cada día, indicando el lugar que visitaré y las actividades que realizaré.

<img width="814" height="613" alt="Captura de Pantalla 2026-11-30 a las 20 50 44" src="https://github.com/user-attachments/assets/42ddc3ef-4e72-4d84-8384-7eeec4e2683b" />


| Día | Evento | Actividades |
|---|---|---|
| 23/11/26 | Llegada a Roma | Vuelo, traslado al alojamiento y descanso. |
| 24/11/26 | Visita al Coliseo | Coliseo, Foro Romano y Palatino. |
| 25/11/26 | Centro histórico | Fontana di Trevi, Panteón y Piazza Navona. |
| 26/11/26 | Vaticano | Plaza de San Pedro y visita al Vaticano. |
| 27/11/26 | Zonas turísticas | Plaza de España y Villa Borghese. |
| 28/11/26 | Barrio de Trastevere | Pasear y conocer la gastronomía italiana. |
| 29/11/26 | Regreso | Últimas actividades y vuelta a casa. |

<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 20 52 32" src="https://github.com/user-attachments/assets/4090fcc8-0a56-45db-a4d8-89c3530d4cc2" />

**Evento repetido**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 00 39" src="https://github.com/user-attachments/assets/cc34b8ec-e36a-49cc-9238-6085273e8b5e" />

He preparado un evento llamado "Llamada a casa" para recordar que tengo que comunicarme con mi familia durante el viaje.

**Recordatorios**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 05 59" src="https://github.com/user-attachments/assets/13ca210a-02c2-411a-9d2f-1156ed25245d" />

Se pueden añadir avisos antes de una actividad para no olvidar los horarios de las visitas o los desplazamientos.

**Invitaciones**
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 09 00" src="https://github.com/user-attachments/assets/990c7dd5-7099-41a3-be6b-473a653c0896" />


También es posible invitar a otras personas a determinados eventos. Así pueden consultar la información y confirmar si asistirán. Yo he invitado a nirache@elpuig.xeill.net.

## 6. Crear una lista de tareas en Google Tasks

Para preparar el viaje también es importante tener una lista con las cosas que hay que hacer antes de salir.

He preparado una lista llamada **PREPARATIVOS VIAJE A ROMA.**

| Nº | Tarea |
|---|---|
| 1 | Comprobar la reserva del vuelo. |
| 2 | Revisar la reserva del hotel. |
| 3 | Preparar el documento de identidad y la documentación necesaria. |
| 4 | Organizar la maleta. |
| 5 | Consultar los horarios del transporte público. |
| 6 | Preparar el presupuesto definitivo. |
| 7 | Consultar las entradas de los monumentos. |
| 8 | Revisar los horarios del vuelo de regreso. |

<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 23 35" src="https://github.com/user-attachments/assets/a3b96e55-dfea-44b0-8db7-a7c7ba8d0078" />

## 7. Compartir el calendario

El calendario también se puede compartir con otras personas para que puedan consultar las actividades.

Los permisos que se pueden utilizar son:

| Permiso | Función |
|---|---|
| Ver solo disponibilidad | Permite consultar cuándo hay eventos ocupados. |
| Ver todos los detalles | Permite consultar la información de los eventos. |
| Modificar eventos | Permite realizar cambios en el calendario. |

Compartir el calendario facilita la organización y permite que otras personas conozcan el itinerario del viaje. Lo he compartido con nirache@elpuig.xeill.net y rusben@elpuig.xeill.net

<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 25 25" src="https://github.com/user-attachments/assets/2e8dd285-0fa0-4eb7-8793-aaf2770debe3" />

La invitacion de nirache@elpuig.xeill.net:
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 27 32" src="https://github.com/user-attachments/assets/d8933211-2ab4-4152-a243-b21f3d54c29d" />



Puede ver mi calendario nirache@elpuig.xeill.net:<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 28 57" src="https://github.com/user-attachments/assets/a2345cad-4d87-4cb5-846a-eec0bd0e84e9" />


# FASE 4. PERMISOS, SEGURIDAD Y COMPROBACIONES

## 1. Revisar quién tiene acceso a los documentos

Es importante comprobar los permisos de los archivos para evitar que personas desconocidas puedan acceder a ellos o modificarlos.

He preparado esta tabla para organizar los accesos:

| Recurso | Acceso | Permiso |
|---|---|---|
| Hoja del presupuesto | Profesor | Comentador |
| Carpeta de Google Drive | Personas autorizadas | Según necesidad |
| Calendario | Profesor | Ver todos los detalles |
| Calendario | Compañero | Ver todos los detalles |
| Mapa de Google Maps | Personas con el enlace | Solo lectura |

Google Drive permisos:
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 34 27" src="https://github.com/user-attachments/assets/d227798e-e3f6-41d4-88f8-a588ff7181fc" />


## 2. Verificación en dos pasos

La verificación en dos pasos es un sistema que aumenta la seguridad de las cuentas de Google.

Consiste en utilizar dos formas de identificación para entrar en una cuenta.
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 37 27" src="https://github.com/user-attachments/assets/fa675094-15ba-441d-aaab-73bb57aa51e0" />


Introducir la contraseña.
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 38 20" src="https://github.com/user-attachments/assets/66fd182c-8dfc-48c7-9aa1-b24982bfea6a" />


Confirmar el acceso mediante un segundo método, como una notificación en el móvil o una llave de seguridad.

Esta función es recomendable porque dificulta que otras personas puedan acceder a una cuenta aunque conozcan la contraseña.

Para comprobarla hay que entrar en:

Cuenta de Google → Seguridad → Verificación en dos pasos.

<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 39 08" src="https://github.com/user-attachments/assets/8dcc8ac4-8624-4ee9-90e0-38f7dc5b3377" />

Activar la verificación:
<img width="1440" height="803" alt="Captura de Pantalla 2026-11-30 a las 21 40 19" src="https://github.com/user-attachments/assets/a37dbe8f-013d-4504-82a0-110b2703bc50" />


## 3. Lista final de pruebas

Esta tabla sirve para comprobar que todos los apartados del trabajo funcionan correctamente.

| Nº | Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| 1 | Abrir el mapa de Roma | Aparece la ruta del viaje. | Pendiente |
| 2 | Consultar el presupuesto | Se muestran los gastos. | Pendiente |
| 3 | Comprobar las fórmulas | Los cálculos son correctos. | Pendiente |
| 4 | Abrir la carpeta de Drive | Se puede acceder a los documentos. | Pendiente |
| 5 | Consultar el calendario | Aparecen los eventos del viaje. | Pendiente |
| 6 | Comprobar los recordatorios | Se muestran los avisos configurados. | Pendiente |
| 7 | Revisar las tareas | Aparecen las tareas creadas. | Pendiente |
| 8 | Compartir el calendario | Las personas autorizadas pueden verlo. | Pendiente |
| 9 | Revisar los permisos de Drive | Cada persona tiene el permiso correcto. | Pendiente |
| 10 | Comprobar la verificación en dos pasos | Se muestra su estado en la cuenta. | Pendiente |
| 11 | Comprobar la etiqueta de Gmail | Aparece correctamente. | Pendiente |
| 12 | Revisar los filtros | Los mensajes se organizan automáticamente. | Pendiente |

