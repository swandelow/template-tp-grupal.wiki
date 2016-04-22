En este proyecto vamos a utilizar en el Workflow:

- Master: branch donde van a ir las versiones que se encuentren en condiciones de Release. (Osea sin errores, ni warnings, etc.) Tiene como condición primordial que nunca se suba una versión que no ande. 

- Develop: aquí es donde iremos trabajando, agregando nuevas Features. Seria como un branch secundario, en donde se desarrollaría el siguiente Release. 

- Feature Branch: cada uno creado para implementar una Feature especifica, necesitada para el proyecto. Si llega a estar en condiciones, se realizara un Merge o Pull Request para poder fusionarlo al Develop.
