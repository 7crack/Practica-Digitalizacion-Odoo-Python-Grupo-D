# Documentación para instalar Odoo 16 en Ubuntu
Esta guía explica paso a paso cómo instalar y configurar Odoo 16 en Ubuntu, incluyendo PostgreSQL, Python y dependencias.

# 1. Instalar y configurar PostgreSQL
Odoo necesita PostgreSQL como base de datos.

## 1.1 Instalar PostgreSQL:
```bash
sudo apt update 

sudo apt install postgresql postgresql-contrib -y
```

## 1.2 Verificar que el servicio está activo: 
```
sudo systemctl status postgresql 
```
#### Si no está activo: 
```
sudo systemctl start postgresql
```
## 1.3 Entrar en Postgresql
```bash
sudo -u postgres psql
```
## 1.4 Crear un usuario que usará Odoo
(ejemplo: daw con contraseña 1234)
```sql
CREATE ROLE daw WITH LOGIN CREATEDB PASSWORD '1234'; 

```
### 1.4.1 verificar:
```bash
\du
```
### 1.4.2 Salir de Postgrest:
```bash
\q
```
## 1.5 Verificar que el rol existe:
```bash
sudo -u postgres psql -c "\du"
```
Deberías ver algo como: 
```
Role name | Attributes 

----------+---------- 

daw       | Create DB 

postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS 

---
```
# 2. Preparar el repositorio de Odoo
## 2.1 Hacer un fork del repositorio oficial de Odoo:   
https://github.com/odoo/odoo.git


## 2.2 Clonar el fork de tu repositorio:

```bash
git clone https://github.com/tu_usuario/odoo.git -b 16.0
cd odoo
```

## 2.3 Configurar Git:
```bash
git config --global core.autocrlf input
git config commit.template `pwd`/commit_template.txt
```

## 2.4 Actualizar paquetes del sistema:
```bash
sudo apt update 

sudo apt upgrade -y
```


# 3. Instalar Python completo y herramientas necesarias
## 3.1 Instalar Python completo y herramientas necesarias: 
```bash
sudo apt install python3 python3-pip python3-venv python3-full build-essential libssl-dev libffi-dev libxml2-dev libxslt1-dev zlib1g-dev libjpeg-dev libpq-dev libldap2-dev libsasl2-dev -y
```
## 3.2 Crear un entorno virtual:
```bash
python3 -m venv venv
```
## 3.3 Activar el entorno virtual:
```bash
source venv/bin/activate
```
## 3.4 Instalar dependencias de Python:
```bash
pip install --upgrade pip setuptools wheel 

pip install -r requirements.txt 


pip install PyPDF2 psycopg2-binary num2words werkzeug==2.2.3 babel lxml[html_clean] html2text xlrd openpyxl decorator pytz passlib Pillow reportlab python-dateutil polib psutil pyOpenSSL
```
## 3.5 Salir del entorno virtual:
```bash
deactivate
```

# 4. Configurar Odoo
## 4.1 Crear el archivo de configuración odoo.conf en la raíz del repositorio:
```bash
nano odoo.conf
```
## 4.2 Contenido del archivo:
```bash
[options] 
addons_path = ./odoo/addons,./extensions 
db_host = False 
db_port = False 
db_user = daw 
db_password = 1234 
admin_passwd = 1234
```
Y guardamos con CTRL+X
# 5. Arrancar Odoo
## 5.1 Activamos otra vez el entorno virtual:
```bash
source venv/bin/activate
```
## 5.2 Ejecutar Odoo:
```bash
python3 odoo-bin -c odoo.conf
```
## 5.3 Abrir Odoo en el navegador:
```
http://localhost:8069
```