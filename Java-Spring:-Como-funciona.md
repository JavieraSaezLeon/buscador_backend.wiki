## Módulos

Spring es bastante grande, por ello el proyecto esta dividido en módulos. No siempre se utiliza en un proyecto todo lo que tiene spring. Particularmente para la parte web se utilizó Spring MVC. 


Spring tiene unos 20 módulos:
![](https://i.blogs.es/79ba59/spring-modules/1366_2000.png)

Se utilizó también Maven como gestor de dependencias. 
Todos los artefactos de Spring se encuentran en el repositorio central. Como utilizamos  el módulo Spring MVC no fue necesario saber que dependencias tiene, ya con Maven se especificó que ibamos usar spring-mvc:

```
<dependencies>
   <dependency>
      <groupid>org.springframework</groupid>
      <artifactid>spring-mvc</artifactid>
      <version>3.0.0.RELEASE</version>
      <scope>runtime</scope>
   </dependency>
</dependencies> 
```