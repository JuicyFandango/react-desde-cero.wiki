# Componentes

Con ECMAScript 6  podemos crear componentes utilizando sus clases y heredando “React.Component”

```ES6
import React from 'react'

class ComponenteTonto extends React.Component
{
	render()
{
	return( <div> <span> Primer Componente! </span> </div> )
}
}
export default ComponenteTonto
```

## render()
Este método es muy importante porque contiene nuestro contenido “HTML” que será renderizado en el navegador cada vez que creemos algún componente o actualizamos algún estado.