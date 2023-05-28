### Escenarios
La presente lista de escenarios con sus respectivas funcionalidades corresponden a la documentación obtenida de haber realizado pruebas exploratorias manuales y que posteriormente deben ser automatizadas mediante pruebas E2E con cypress.


**Login**



* Campo email tiene restricción permite un máximo de 74 caracteres

<table>
  <tr>
   <td>
1
   </td>
   <td>Ingresar 73 caracteres  y al resto de campos valores que permitan crear un usuario
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida usuario y contraseña incorrecto, y como los caracteres no sobrepasan el límite del campo, se valida la clase de error no se le haya agregado a este
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>Ingresar 74 caracteres  y al resto de campos valores que permitan crear un usuario
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida usuario y contraseña incorrecto, y como los caracteres no sobrepasan el límite del campo, se valida la clase de error no se le haya agregado a este
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>Ingresar 75 caracteres  y al resto de campos valores que permitan crear un usuario
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida usuario y contraseña incorrecto, y como los caracteres sobrepasan el límite del campo, se valida la clase de error que se le agrega a este
   </td>
  </tr>
</table>


**Tags**



* Campo description permite un máximo de 500 caracteres

<table>
  <tr>
   <td>
4
   </td>
   <td>Ingresar 499 caracteres  y al resto de campos valores que permitan crear un tag
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>Ingresar 500 caracteres  y al resto de campos valores que permitan crear un tag
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>Ingresar 501 caracteres  y al resto de campos valores que permitan crear un tag
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase error
   </td>
  </tr>
</table>




* Campo meta title permite un máximo de 70 caracteres

<table>
  <tr>
   <td>
7
   </td>
   <td>Ingresar 69 caracteres  y al resto de campos valores que permitan actualizar la meta data
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>Ingresar 70 caracteres  y al resto de campos valores que permitan actualizar la meta data
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>Ingresar 71 caracteres  y al resto de campos valores que permitan actualizar la meta data
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo description permite un máximo de 156 caracteres

<table>
  <tr>
   <td>
10
   </td>
   <td>Ingresar 155 caracteres  y al resto de campos valores que permitan actualizar la meta data
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>Ingresar 156 caracteres  y al resto de campos valores que permitan actualizar la meta data
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>Ingresar 157 caracteres  y al resto de campos valores que permitan actualizar la meta data
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo canonical URL

<table>
  <tr>
   <td>
13
   </td>
   <td>Ingresar url con formato incorrecto
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css de error
   </td>
  </tr>
  <tr>
   <td>14
   </td>
   <td>Ingresar url con formato correcto
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se pueda actualizar la metadata
   </td>
  </tr>
</table>




* Campo twitter title permite un máximo de 70 caracteres

<table>
  <tr>
   <td>
15
   </td>
   <td>Ingresar 69 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>16
   </td>
   <td>Ingresar 70 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>17
   </td>
   <td>Ingresar 71 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo twitter description permite un máximo de 156 caracteres

<table>
  <tr>
   <td>
18
   </td>
   <td>Ingresar 155 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>19
   </td>
   <td>Ingresar 156 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>20
   </td>
   <td>Ingresar 157 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo facebook title permite un máximo de 70 caracteres

<table>
  <tr>
   <td>
21
   </td>
   <td>Ingresar 69 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>22
   </td>
   <td>Ingresar 70 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>23
   </td>
   <td>Ingresar 71 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo facbook description permite un máximo de 156 caracteres

<table>
  <tr>
   <td>
24
   </td>
   <td>Ingresar 155 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>25
   </td>
   <td>Ingresar 156 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>26
   </td>
   <td>Ingresar 157 caracteres  y al resto de campos valores que permitan actualizar la información de la red social twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>


**General**



* Campo titulo de metadata permite un máximo de 70 caracteres

<table>
  <tr>
   <td>
27
   </td>
   <td>Ingresar 155 caracteres  y al resto de campos valores que permitan actualizar la información de la metadata
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>28
   </td>
   <td>Ingresar 156 caracteres  y al resto de campos valores que permitan actualizar la información de la metadata
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>29
   </td>
   <td>Ingresar 157 caracteres  y al resto de campos valores que permitan actualizar la información de la metadata
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo descripción de metadata permite un máximo de 70 caracteres

<table>
  <tr>
   <td>
30
   </td>
   <td>Ingresar 155 caracteres  y al resto de campos valores que permitan actualizar la información de la metadata
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>31
   </td>
   <td>Ingresar 156 caracteres  y al resto de campos valores que permitan actualizar la información de la metadata
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que el tag se pueda crear el tag
   </td>
  </tr>
  <tr>
   <td>32
   </td>
   <td>Ingresar 157 caracteres  y al resto de campos valores que permitan actualizar la información de la metadata
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida que se asigne una clase css error
   </td>
  </tr>
</table>




* Campo url redes sociales , sin importar el texto ingresado debe construirse una url válida

<table>
  <tr>
   <td>
33
   </td>
   <td>Ingresar caracteres aleatorios a la url de twitter
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida la url construida
   </td>
  </tr>
  <tr>
   <td>34
   </td>
   <td>Ingresar caracteres aleatorios a la url de facebook
   </td>
   <td>Aleatorio
   </td>
   <td>Se valida la url construida
   </td>
  </tr>
</table>

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.844 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Sun May 21 2023 19:14:31 GMT-0700 (PDT)
* Source doc: Documento sin título
* Tables are currently converted to HTML tables.
----->

**Post**

* Creacion de post


<table>
  <tr>
   <td>35
   </td>
   <td>Creación de post exitosa
   </td>
   <td>Apriori
   </td>
   <td>El post se crea exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
  <tr>
   <td>36
   </td>
   <td>Creación de post sin contenido
   </td>
   <td>Aleatorio
   </td>
   <td>El post se publica exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
  <tr>
   <td>37
   </td>
   <td>Crear post con seccion “setting”
   </td>
   <td>Apriori
   </td>
   <td>El post se publica exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
  <tr>
   <td>38
   </td>
   <td>Crear post sobrepasando el tamaño permitido del título, no genera mensaje de alerta
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, sin embargo, la aplicación no notifica que se ha sobrepasado el límite, simplemente no habilita la opción de publicar
   </td>
  </tr>
  <tr>
   <td>39
   </td>
   <td>Crear post sobrepasando el tamaño permitido del título, genera mensaje de alerta
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, sin embargo, la aplicación en este caso habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>40
   </td>
   <td>Crear post sobrepasando el tamaño permitido campo “except” de la opción settings 
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo except sobrepaso el límite permitido y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>41
   </td>
   <td>Crear post con sección “Metadata”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El post se publica exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
  <tr>
   <td>42
   </td>
   <td>Crear post con sección “Metadata”, url invalida
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo url tiene un url invalida y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>43
   </td>
   <td>Crear post con sección “Metadata”, titulo sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo meta-ttile ha sobrepasado los limites y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>44
   </td>
   <td>Crear post con sección “Metadata”, descripción sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo meta-description ha sobrepasado los limites y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>45
   </td>
   <td>Crear post con sección “Twitter”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El post se publica exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
  <tr>
   <td>46
   </td>
   <td>Crear post con sección “Twitter”, titulo sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo twitter-ttile ha sobrepasado los límites y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>47
   </td>
   <td>Crear post con sección “Twitter”, descripción sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo twitter-description ha sobrepasado los límites y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>48
   </td>
   <td>Crear post con sección “Facebook”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El post se publica exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
  <tr>
   <td>49
   </td>
   <td>Crear post con sección “Facebook”, titulo sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo acebook-ttile ha sobrepasado los límites y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>50
   </td>
   <td>Crear post con sección “Facebook”, descripción sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El post no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el post, la aplicación informa que el campo facebook-description ha sobrepasado los límites y no permite crear el post, el post no se evidencia en la lista de post creados
   </td>
  </tr>
  <tr>
   <td>52
   </td>
   <td>Crear post con sección “Code injection”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El post se publica exitosamente y se puede evidenciar en la lista de post
   </td>
  </tr>
</table>

**Pages**

* Creacion de pages


<table>
  <tr>
   <td>53
   </td>
   <td>Creación de page exitosa
   </td>
   <td>Apriori
   </td>
   <td>El page se crea exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
  <tr>
   <td>54
   </td>
   <td>Creación de page sin contenido
   </td>
   <td>Aleatorio
   </td>
   <td>El page se publica exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
  <tr>
   <td>55
   </td>
   <td>Crear page con seccion “setting”
   </td>
   <td>Apriori
   </td>
   <td>El page se publica exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
  <tr>
   <td>56
   </td>
   <td>Crear page sobrepasando el tamaño permitido del título, no genera mensaje de alerta
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, sin embargo, la aplicación no notifica que se ha sobrepasado el límite, simplemente no habilita la opción de publicar
   </td>
  </tr>
  <tr>
   <td>57
   </td>
   <td>Crear page sobrepasando el tamaño permitido del título, genera mensaje de alerta
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, sin embargo, la aplicación en este caso habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>58
   </td>
   <td>Crear page sobrepasando el tamaño permitido campo “except” de la opción settings 
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo except sobrepaso el límite permitido y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>59
   </td>
   <td>Crear page con sección “Metadata”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El page se publica exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
  <tr>
   <td>60
   </td>
   <td>Crear page con sección “Metadata”, url invalida
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo url tiene un url invalida y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>61
   </td>
   <td>Crear page con sección “Metadata”, titulo sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo meta-ttile ha sobrepasado los limites y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>62
   </td>
   <td>Crear page con sección “Metadata”, descripción sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo meta-description ha sobrepasado los limites y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>63
   </td>
   <td>Crear page con sección “Twitter”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El page se publica exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
  <tr>
   <td>64
   </td>
   <td>Crear page con sección “Twitter”, titulo sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo twitter-ttile ha sobrepasado los límites y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>65
   </td>
   <td>Crear page con sección “Twitter”, descripción sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo twitter-description ha sobrepasado los límites y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>66
   </td>
   <td>Crear page con sección “Facebook”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El page se publica exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
  <tr>
   <td>67
   </td>
   <td>Crear page con sección “Facebook”, titulo sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo Facebook-ttile ha sobrepasado los límites y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>68
   </td>
   <td>Crear page con sección “Facebook”, descripción sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El page no se publica, la aplicación habilita la opción de publicar, cuando se intenta publicar el page, la aplicación informa que el campo facebook-description ha sobrepasado los límites y no permite crear el page, el page no se evidencia en la lista de page creados
   </td>
  </tr>
  <tr>
   <td>69
   </td>
   <td>Crear page con sección “Code injection”, dentro de  “setting”
   </td>
   <td>Apriori
   </td>
   <td>El page se publica exitosamente y se puede evidenciar en la lista de page
   </td>
  </tr>
</table>

**Staff**

* Edición campo staff


<table>
  <tr>
   <td>70
   </td>
   <td>Edicion nombre completo miembro owner del staff
   </td>
   <td>Pseudoaleatorio
   </td>
   <td>El estado del boton cambia a Saved y se evidencia el nuevo nombre 
   </td>
  </tr>
  <tr>
   <td>71
   </td>
   <td>Edicion nombre completo miembro owner del staff, sobrepasa el limite
   </td>
   <td>Aleatorio
   </td>
   <td>El estado cambia a Retry y se evidencia el nombre anterior
   </td>
  </tr>
  <tr>
   <td>72
   </td>
   <td>Edicion email invalido miembro owner del staff
   </td>
   <td>Aleatorio
   </td>
   <td>El estado cambia a Retry y se evidencia el nombre anterior
   </td>
  </tr>
  <tr>
   <td>73
   </td>
   <td>Edicion locación miembro owner del staff
   </td>
   <td>Pseudoaleatorio
   </td>
   <td>El estado del boton cambia a Saved y se evidencia la nueva locación
   </td>
  </tr>
  <tr>
   <td>74
   </td>
   <td>Edicion locación miembro owner del staff, sobrepasa tamaño locación
   </td>
   <td>Aleatorio
   </td>
   <td>El estado del boton cambia a Retry y se evidencia la anterior locación
   </td>
  </tr>
  <tr>
   <td>75
   </td>
   <td>Edición webside miembro owner del staff
   </td>
   <td>Pseudoaleatorio
   </td>
   <td>El estado del boton cambia a Saved y se evidencia el nuevo webside
   </td>
  </tr>
  <tr>
   <td>76
   </td>
   <td>Edición webside sobrepasa tamaño, miembro owner del staff
   </td>
   <td>Aleatorio
   </td>
   <td>El estado del boton cambia a Retry y se evidencia el anterior webside
   </td>
  </tr>
  <tr>
   <td>77
   </td>
   <td>Edición Facebook url miembro owner del staff
   </td>
   <td>Pseudoaleatorio
   </td>
   <td>El estado del boton cambia a Saved y se evidencia la nueva url de facebook
   </td>
  </tr>
  <tr>
   <td>78
   </td>
   <td>Edición Facebook url invalido caracteres especiales, miembro owner del staff
   </td>
   <td>Aleatorio
   </td>
   <td>El estado del boton cambia a Retry y se evidencia el anterior Facebook url
   </td>
  </tr>
  <tr>
   <td>79
   </td>
   <td>Edición Twitter, miembro owner del staff
   </td>
   <td>Pseudoaleatorio
   </td>
   <td>El estado del boton cambia a Saved y se evidencia la nueva url de Twitter
   </td>
  </tr>
  <tr>
   <td>80
   </td>
   <td>Edición Twitter url invalido caracteres especiales, miembro owner del staff
   </td>
   <td>Aleatorio
   </td>
   <td>El estado del boton cambia a Retry y se evidencia el anterior Twitter url
   </td>
  </tr>
  <tr>
   <td>81
   </td>
   <td>Edición Bio, miembro owner del staff
   </td>
   <td>Pseudoaleatorio
   </td>
   <td>El estado del boton cambia a Saved y se evidencia la nueva Bio
   </td>
  </tr>
  <tr>
   <td>82
   </td>
   <td>Edición Bio, sobrepasa el limite miembro owner del staff
   </td>
   <td>Aleatorio
   </td>
   <td>El estado del boton cambia a Retry y se evidencia el anterior Bio
   </td>
  </tr>
</table>

**Perfil**



* Campo nombre

<table>
  <tr>
   <td>
83
   </td>
   <td>Ingresar 100 caracteres al campo
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
  <tr>
   <td>84
   </td>
   <td>Ingresar 3 caracteres al campo
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que no exista clase css de error en el elemento
   </td>
  </tr>
</table>




* Campo email

<table>
  <tr>
   <td>
85
   </td>
   <td>Formato de email inválido
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
  <tr>
   <td>86
   </td>
   <td>Formato de email válido
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que no exista clase css de error en el elemento
   </td>
  </tr>
</table>




* Campo web

<table>
  <tr>
   <td>
87
   </td>
   <td>Formato de url válido
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
  <tr>
   <td>88
   </td>
   <td>Formato de url inválido
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
</table>




* Campo ubicación

<table>
  <tr>
   <td>
89
   </td>
   <td>Agregar ubicación válida
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
  <tr>
   <td>90
   </td>
   <td>Agregar ubicación inválida
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
</table>




* Campo biografía

<table>
  <tr>
   <td>
91
   </td>
   <td>Ingresar 201 caracteres 
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
  <tr>
   <td>92
   </td>
   <td>Ingresar 199 caracteres 
   </td>
   <td>Dinámico
   </td>
   <td>Se valida que exista clase css de error en el elemento
   </td>
  </tr>
</table>
