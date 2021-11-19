## Buenas practicas en el merge

Con el objetivo de no entorpecer el trabajo ageno y poder solicitar ayuda si es necesario, uno debe resolver los conflictos entre ramas en su rama de trabajo, para lograr eso ejecutamos los siguientes pasos;

1) Nos movemos a la rama donde estamos trabajando de forma secundaria con el comando

`git checkout <nombre_la_rama_secundaria>`

2) Hacemos el merge trallendo los cambios de la rama principal de trabajo (sea main, develop o la del equipo) hacia nuestra rama.

`git merge <nombre_de_rama_principal_de_Trabajo>`

3) Resolvemos los conflictos si es que los hay. Si no llega a ver, vamos directo al paso 4. Si llega a ver algun conflicto es necesario resoverlo y hacer un nuevo commit explicando que se resolvio. Cuando ocurra un conflicto, los archivos donde Git no puedo resolver el conflicto solo, entran a un estado espacial llamado 'unmerge'. Debemos resolver el conflicto y crear un nuevo commit. 

`git status`
`git add .`
`git commit -m "Mensaje explicando que decision tomaste"`

4) Habiendo resuelto los conflictos, me muevo a la rama principal de trabajo y hago merge en el sentido opuesto. Si el merge anterior salio bien, en este caso deberiamos tener un merge sin conflicos.

`git checkout <nombre_de_rama_principal_de_trabajo>`
`git merge <nombre_la_rama_secundara>`

