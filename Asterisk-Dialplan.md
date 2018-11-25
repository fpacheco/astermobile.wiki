# Principal

* No se deben crear usuarios con el User manager
* No (NO) hay que agregar register tal como: 
``` bash 
# Esto no es necesario!!!!!!!!!!!
# No hay que ponerlo
# OJO: [general] ya está en extensions.conf ... no hace falta en freepbx 
[general]
register => MY_USERNAME:MY_PASSWORD@pbx.igs.co.ao
```
# Los teléfonos
## Los internos
* IGS UY: 101, 102, 103, etc.
* IGS AO: 101, 102, 103, etc.

## Los números
* UY: Caract=598, 099XXXXXX, 4XXXXXXX, 2XXXXXXX
* AO: Caract=244, ???

# Los trunks
Uno en cada servidor asterisk.
 
Crear un IAX trunk con: 

PEER Details:
```
;;host=odoo.ingesur.com.uy
host=192.168.1.200
username=IAX_igs_AO
secret=123456789
type=friend
context=from-internal
qualify=yes
qualifyfreqok=25000
transfer=no
trunk=yes
requirecalltoken=no
forceencryption=yes
encryption=yes
auth=md5
```
User details:
```
secret=123456789
type=user
context=from-internal
```
El **_context=from-internal_** me da la posibilidad de llamar directo. 

# Los Routes
* IGS UY: Disca 0244|. (lo que quiera) y llama a internos (IGS AO) o fonos en Angola;   
* IGS AO: Disca 0598|. (lo que quiera) y llama a internos (IGS UY) o fonos en Uruguay.   

# Utiles
Para recargar:
``` bash 
asterisk -r -x "core reload"
```
Para ver registrados (en nuestro caso no hay registers):
``` bash 
asterisk -r -x "iax2 show registry"
```
