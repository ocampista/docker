# Usar una imagen base de Python (slim para menor tamaño)
FROM python:3.11-slim

# Establecer el directorio de trabajo dentro del contenedor
WORKDIR /app

# Copiar el código fuente del backend al contenedor
COPY . /app/

# Instalar las dependencias necesarias (Flask, Flask-CORS, MySQL connector)
RUN pip install --no-cache-dir flask flask-cors mysql-connector-python

# Variable de entorno para indicar el módulo Flask principal
ENV FLASK_APP=app.py

# Exponer el puerto en el que corre Flask (5000)
EXPOSE 5000

# Comando por defecto para lanzar la aplicación (Flask en modo producción)
CMD ["flask", "run", "--host=0.0.0.0"]
