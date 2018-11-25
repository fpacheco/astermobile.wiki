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
# Trunks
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
Marcar Intracompany. El context=from-internal me da la posibilidad de llamar directo. 

# Utiles
Para recargar:
``` bash 
asterisk -r -x "core reload"
```
Para ver registrados:
``` bash 
asterisk -r -x "iax2 show registry"
```
