# Como probar el plugin

### Pre-requisitos
- Tener docker instalado

### Pasos

1. Descargar Worpdress https://es.wordpress.org/download/ y descomprimirlo 
2. Copiar el archivo "[docker-compose-yml](https://github.com/Socomarca/socomarca-random-erp-sync-for-woocommerce/blob/main/docker-compose.yml)" de este proyecto, dentro de la carpeta de wordpress
3. Clonar el repositorio de este proyecto en la carpeta de wordpress en la carpeta "wp-content/plugins"
4. Ingresar a la carpeta root de wordpress y ejecutar el comando `docker compose up -d`

Esto levantara un contenedor de wordpress con el plugin instalado.

### Ingresar a Wordpress

1. Ingresar a la url `http://localhost:8000`
2. Instalar Wordpress

Accesos de MySQL (estan en el archivo "docker-compose.yml"):

```
MYSQL_DATABASE: socomarca_wp
MYSQL_USER: socomarca
MYSQL_PASSWORD: socomarca123
MYSQL_ROOT_PASSWORD: root123
```

3. Activar el plugin "Socomarca"
4. Ir a la sección **wp-admin/admin.php?page=socomarca-configuration** y activar el plugin

### Credenciales de Random ERP
- URL API: http://seguimiento.random.cl:3003
- Usuario API: demo@random.cl
- Contraseña API: d3m0r4nd0m3RP
- Código empresa: 01
- RUT empresa: 134549696
