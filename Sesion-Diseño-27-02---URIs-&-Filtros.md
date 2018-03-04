La URI tiene una estructura estandar para todos los stakeholders, en este caso siendo _"alarma/idApto/tipo/fecha"_. Los filtros son los que deciden el tipo de stakeholder en este caso, los posibles filtros que se van a aplicar en esta entrega son: 
* Propietario _"alarma/idApto/+/fecha"_ 
* Seguridad privada _"alarma/+/tipo/fecha"_ 

Siendo posible variar esto despues del +.

Desde la parte fisica se espera mandar a node red por puerto serial la información de las alertas y le healtcheck. Por lo que, se usará un protocolo para la identficación de mensajes:

## ID_ARDUINO:ID_APTO:información

Donde tipo corresponde a ALERTA o HEALTCHECK e información es el posible tipo de alerta. Ahora bien, ya que se manejarán diferentes alertar, se utilizarán números, empezando desde 0, para identificarlas.

| Identificador | Tipo                  |
| ------------- | --------------------- |
| 0             | HEALTCHECK            | 
| 1             | Puerta Abierta        |
| 2             | Apertura no permitida |
| 3             | Apertura sospechosa   |

A manera de ejemplo se presenta una trama de alerta de puerta abierta:

### AR01:1:1

Ahora bien, en cuanto al hub, que se encargará de interpretar la trama serial, agregar el timestap y enviar la información en formato **JSON** al servidor **MQTT**, usará el siguiente formato **JSON**:

```json
{
    "id_cerradura": "AR01",
    "alerta": 1,
    "fecha": "dd MMM yyyy HH:mm:ss,SSS",
    "id_apto": 1
}
```