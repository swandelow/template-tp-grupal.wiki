En este proyecto vamos a utilizar el siguiente Workflow:

- _**Master**_: branch donde van a ir las versiones que se encuentren en condiciones de Release, es decir sin errores, ni warnings, ni tests que no pasen, ni nada que genere conflicto. Tiene como condición primordial que nunca se suba una versión que no ande. 

- _**Develop**_: aquí es donde iremos agregando nuevas Features. Es un branch secundario en donde se desarrollará el siguiente Release. 

- _**Feature Branch**_: cada uno creado para implementar una Feature especifica, necesitada para el proyecto. Si el mismo se encuentra en condiciones optimas y correctas, se realizará un Merge o Pull Request para poder fusionarlo al Develop.
