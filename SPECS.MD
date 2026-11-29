Backend de App para realizar tareas del hogar con recordatorios y logros

specs:
 - **Nombre del Proyecto**: Logroxc
 - **Descripción**: Logroxc es una aplicación de backend diseñada para ayudar a 
                    realizar las tareas diaras del hogar con recordatorios y logros. 
                    La aplicación permite al administrador crear tareas, establecer 
                    recordatorios y marcar logros cuando se complete una tarea. 
                    el usuario recibe las tareas y recordatorios en su dispositivo
                    y recibe notificaciones cuando sea el momento ademas de acumular puntuiacion.
                    el objetivo es mejorar la eficiencia y organización del hogar.
                    La aplicación se desarrollará en Node.js y Express.
 - **Funcionalidades**:
    - Creación de usuarios (Administrador)
    - Crear tareas (Administrador, ususarios)
    - Adminstrdaor establecer recordatorios para tareas(administrador, usuarios)
    - Asignar puntos a las tareas(Adminstrador)
    - Marcar logros cuando se complete una tarea(usuarios) 
    - Crear logros y recompensas digitales como iconeos y badges (Administrador)
    - Ver logros y puntos acumulados(administrado y usuarios)
 - **Requisitos tecnicos**:
    - Node.js 
    - MongoDB 
    - auth para cada usuario y el administrador
    - Express para el backend
    - dotenv para variables de entorno
    - JWT para autenticación
    - Mongoose para ORM de MongoDB
    