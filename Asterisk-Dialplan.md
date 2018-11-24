# Registro del IAX externo
En iax.conf o mejor dicho en iax_registrations.conf o en iax_registrations_custom.conf debo agregar:

``` bash 
# OJO: [general] ya está en extensions.conf ... no hace falta en freepbx 
[general]
register => MY_USERNAME:MY_PASSWORD@pbx.igs.co.ao
```

Para recargar:
``` bash 
asterisk -r -x "core reload"
```

Para ver registrados:
``` bash 
asterisk -r -x "iax2 show registry"
```
