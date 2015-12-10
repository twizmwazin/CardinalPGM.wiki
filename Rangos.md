Felicitaciones! Ya has configurado el servidor, ¿ahora que?.

#Configurando Rangos y Insignias
Si usted ya ha abierto el servidor al menos una vez, en la carpeta `plugins/Cardinal` encontraras el archivo `ranks.xml`.
Abra `ranks.xml` y empiece a editar.

## Etiqueta `<rank>`

Actualmente, Cardinal soporta 5 atributos.

| Atributo | Valor                                                              | Uso                                            | Ejemplo                                    |
|------------|----------------------------------------------------------------------|---------------------------------------------------|----------------------------------------------|
| `name`     | Cualquier palabra.                                                          | Define el nombre del rango.                     | `<rank name="InternetFamous">`               |
| `staff`    | `true` o `false` (Verdadero o falso.)                                                   | Establece si el jugador es miembro de Staff/Personal. Por defecto `false`.             | `<rank name="SeniorModerator" staff="true">` |
| `default`  | `true` o `false`                                                    | Establece si es el rango predeterminado. Por defecto `false`.      | `<rank name="Default" default="true">`       |
| `flair`    | Cualquier palabra/signo. El simbolo § (Usado para dar color en Minecraft) es reemplazado con `` ` `` ( Acento grave). | Da a jugador una insignia con un simbolo o palabra antes del nombre. Por defecto no esta activado.| ``<rank name="SeniorModerator" flair="`4❖">``  |
| `parent`   | Cualquier nombre dado en otro rango ( `name` ).                                              | Copia los atributos del rango definido.  Por defecto no esta activado.   |                                              |

Ejemplo usando todos los atributos:
``<rank name="Moderator" staff="true" flair="`c❖" parent="Default" Default="false">``