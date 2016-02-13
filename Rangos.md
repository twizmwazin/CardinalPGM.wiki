¡Felicidades! Ya has configurado el servidor. ¿Ahora qué?

#Configurando Rangos e Insignias
Si ya has abierto el servidor al menos una vez, en la carpeta `plugins/Cardinal` encontrarás el archivo `ranks.xml`.
Abre `ranks.xml` y empieza a editar.

## Etiqueta `<rank>`

En estos momentos, Cardinal soporta cinco atributos.

| Atributo | Valor                                                              | Uso                                            | Ejemplo                                    |
|------------|----------------------------------------------------------------------|---------------------------------------------------|----------------------------------------------|
| `name`     | Cualquier palabra.                                                          | Define el nombre del rango.                     | `<rank name="InternetFamous">`               |
| `staff`    | `true` o `false` (Verdadero o falso.)                                                   | Establece si el jugador es miembro de Staff/Personal. Por defecto `false`.             | `<rank name="SeniorModerator" staff="true">` |
| `default`  | `true` o `false`                                                    | Establece si es el rango predeterminado. Por defecto `false`.      | `<rank name="Default" default="true">`       |
| `flair`    | Cualquier palabra/signo. El simbolo § (Usado para dar color en Minecraft) es reemplazado con `` ` `` ( Acento grave). | Da a jugador una insignia con un simbolo o palabra antes del nombre. Por defecto no está activado.| ``<rank name="SeniorModerator" flair="`4❖">``  |
| `parent`   | Cualquier nombre dado en otro rango ( `name` ).                                              | Copia los atributos del rango definido.  Por defecto no está activado.   |                                              |

Ejemplo usando los cinco atributos:
``<rank name="Moderator" staff="true" flair="`c❖" parent="Default" Default="false">``