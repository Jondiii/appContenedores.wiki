Para que .gitignore funcione correctamente, tenemos que hacer lo siguiente:

1. Añadir la ruta relativa de los ficheros que no queramos que se suban a GitHub.

2. Realizar alguna modificación **solo** en dichos ficheros y añadir los cambios a la sección _Staged Changes_ de Visual Studio Code.
   2.1. **Importante**: hacer commit&push de todos los ficheros que sí queramos seguir subiendo y actualizando a GitHub antes de este paso. De lo contrario, estos ficheros serán eliminados del repositorio online.

3. En el cmd, en la carpeta raíz del proyecto, introducir, en orden, los siguientes comandos:
`git rm -r --cached .
git add .`

4. Finalmente, hacer commit:
`git commit -m "[mensaje de commit]"`