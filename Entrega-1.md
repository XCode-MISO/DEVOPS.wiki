## Despliegue inmutable

### Cantidad de instancias utilizadas.

Se configuró el environment de AWS Beanstalk para que desplegara con una sólo instancia. En este caso, por lo que el despliegue es inmutable no se necesita tener varias instancias. Esto por lo visto en la documentación de AWS, donde este tipo de balanceo verifica que la actualización de configuraciones se hace e2e de manera exitosa. [documentación de aws](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environmentmgmt-updates-immutable.html#:~:text=You%20can%20enable%20and%20configure%20immutable%20updates%20in,the%20name%20of%20your%20environment%20from%20the%20list.)

### Describa la manera como validó que el despliegue estaba en ejecución.

Para validar que el despliegue estuviera en ejecución se hizo un llamado a la url de dominio de aws beanstalk. En este caso [a esta](http://immutable-beanstalk-env.eba-ccx2tf7k.us-east-1.elasticbeanstalk.com/). Con el path `/blacklists/test@gmail.com` y un Bearer token válido.

![image](https://github.com/user-attachments/assets/721a66f2-602e-44ec-b68a-890cdae23d3c)

### El tiempo total de un despliegue (en minutos y segundos).

Como se ve en la imágen inferior, se demoró 11 minutos en desplegar desde 0. 

![image](https://github.com/user-attachments/assets/a6d46584-7456-4507-a8df-7f9b0dc3b7e0)

### Si el despliegue se realizó sobre las instancias iniciales o sobre nuevas instancias.

El despliegue se hizo sobre una nueva instancia. Se puede ver en las imágenes del siguiente punto:

### Capturas de pantallas de la consola de AWS con los resultados del proceso de  despliegue.

![image](https://github.com/user-attachments/assets/a42f13cd-b909-4b11-ae54-680cce90afe6)

### Hallazgos encontrados de la estrategia de despliegue

La estrategia de despliegue es segura, pero demorada. Si se cometen errores las anteriores instancias siguen vivas y no se eliminan hasta que se verifica que el despliegue funcionó en su totalidad.