# Configurar el entorno de trabajo

Necesitamos condigurar el entorno de trabajo local a nivel global para que valga para todos los repositorios en la computado.

    git config --global user.name <userName>

    git config --global user.email <userEmail>

Confirmo que la configuracion fue exitosa.

    git config --globla -l

Si me equivoque, puedo borrar utilizando el siguiente comando.

    git config --global --unset <variable>


