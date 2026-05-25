FROM php:8.2-apache

# Actualizar paquetes e instalar dependencias necesarias para las extensiones
RUN apt-get update && \
    apt-get install -y libzip-dev && \
    docker-php-ext-install pdo_mysql mysqli zip

# Opcional: Asegurar que la extensión está habilitada
RUN docker-php-ext-enable pdo_mysql

# Establecer el directorio de trabajo
WORKDIR /var/www/html

# Copiar archivos de la aplicaci\C3\B3n (opcional)
# COPY . /var/www/html/

# Exponer puerto 80
EXPOSE 80

# Comando para arrancar Apache en primer plano
CMD ["apache2-foreground"]
