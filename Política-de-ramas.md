### Flujo de trabajo
Se empleará el flujo de trabajo de **GitHub flow**.
* Se emplearán ramas para trabajar de forma aislada en la implementación de _features_ asociadas a _issues_.
* La versión en _master_ se mantendrá ejecutable en todo momento.
* Una vez finalizado el desarrollo en una rama (y garantizada su estabilidad): 
    1. Se actualizará con el contenido de _master_. 
    2. Se resolverán los conflictos ocasionados en la rama. 
    3. Se creará una pull request con _master_.
    4. Se cerrarán las ramas una vez integradas en _master_.

### Nomenclatura de ramas
Los nombres de las ramas se adherirán al siguiente formato: `<issue id>-<descriptive-name>`

#### Ejemplos 
**Issue**: D02-G-13-Administrator dashboards  
**Issue Id**: #7  
**Rama**: 7-g-administrator-dashboards  

**Issue**: D02-G-Feature grouping 1  
**Issue Id**: #27  
**Rama**: 27-g-feature-grouping-1  

**Issue**: D02-S1-Feature grouping  
**Issue Id**: #26  
**Rama**: 26-s1-feature-grouping  
