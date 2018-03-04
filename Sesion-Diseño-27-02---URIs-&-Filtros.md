La URI tiene una estructura estandar para todos los stakeholders, en este caso siendo _"alarma/idApto/tipo/fecha"_. Los filtros son los que deciden el tipo de stakeholder en este caso, los posibles filtros que se van a aplicar en esta entrega son: 
* Propietario _"alarma/idApto/+/fecha"_ 
* Seguridad privada _"alarma/+/tipo/fecha"_ 

Siendo posible variar esto despues del +.

Desde la parte fisica se espera mandar a node red por puerto serial la información de las alertas y le healtcheck. Por lo que, se usará un protocolo para la identficación de mensajes:

## ALERTA::TIPO::ID_CERRADURA

Donde tipo corresponde a ALERTA o HEALTCHECK e información es el posible tipo de alerta. Ahora bien, ya que se manejarán diferentes alertar, se utilizarán números, empezando desde 0, para identificarlas.

| Identificador | Tipo                  |
| ------------- | --------------------- |
| -1             | HEALTCHECK            | 
| 0             | Puerta Abierta        |
| 1             | Apertura no permitida |
| 2             | Apertura sospechosa   |

A manera de ejemplo se presenta una trama de alerta de puerta abierta:

### ALERTA::1::555

Ahora bien, en cuanto al hub, que se encargará de interpretar la trama serial, agregar el timestap y enviar la información en formato **JSON** al servidor **MQTT**, usará el siguiente formato **JSON**:

```json
"{
"sensetime":"2018-03-04T14:49:46.499Z",
"alert":{
    "type":2,
    "idCerradura":5
    }
}"
```