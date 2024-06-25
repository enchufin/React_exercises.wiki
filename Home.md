 descripción codigo
| Commit | Description | Code |
|----------|----------|----------|
|  [3fff9c7](https://github.com/enchufin/React_exercises/tree/3fff9c772405d8091c73227a05f17a1ca8a72753)  | Inicio de la sección RespondingEvents con el ejercicio personal de listado de botones  | [< />](https://github.com/enchufin/React_exercises/commit/3fff9c772405d8091c73227a05f17a1ca8a72753)  |
[f2e1cc4](https://github.com/enchufin/React_exercises/tree/f2e1cc4574d1ee1866be2fbdd70cdf24a60e9aef) | linter pedia la validación de props solución PropTypes de la biblioteca prop-types | [< />](https://github.com/enchufin/React_exercises/commit/f2e1cc4574d1ee1866be2fbdd70cdf24a60e9aef) 


![Captura de Pantalla 2024-06-09 a las 15 41 34](https://github.com/enchufin/React_exercises/assets/6702744/ec6a8f73-86d2-403b-85f5-78b015821a02)

``````React.js
import React, { useState } from 'react';

export default function ListaDeBotones() {

  /* partiendo de una lista inicial en una constante 
  he pasado a un useState para poder setearla y darle
  funcionalidad al boton de borrar (filtrando la lista)
  */
  const [miLista, setMiLista] = useState([
    {id: 0, texto: 'react.dev', url:'https://react.dev/learn/responding-to-events'},
    {id: 1, texto: 'albertprofe', url:'https://albertprofe.dev/'},
    {id: 2, texto: 'Full Stack Open', url:'https://fullstackopen.com/es/'}
  ]);

  /* funcion para manejar el click de los dos botones
  si la url es false o null  se entiende que es un botón para borrar de la lista. 

  Por el contrario al tener url entiende que es el boton de navegación
  y abre el contenido en newWindow. 
  */
  function handleClick(url, id){
    if (!url) {
  /*           filtramos todos los que no coinciden (todos menos uno)*/
      setMiLista(miLista.filter(btn => btn.id !== id));
    } else {
      window.open(url, 'newWindow');
    }
  }

  /* Componente Boton al que se le pasa por props el texto, 
  la url y el id. encontramos el trigger para el handleClick
  */
  function Boton({texto, url, id}){
    return (
      <button onClick={()=>handleClick(url, id)} >
        {texto}
      </button>
    );
  }

  return (
    <>
      <h1>Lista De Botones</h1>
      <ul className="listaNavegador">
        {miLista.map(btn => (
          <li key={btn.id}>
            <Boton texto={btn.texto} url={btn.url} />
            <Boton texto="X"  url="" id={btn.id} />
          </li>
        ))}
      </ul>
    </>
  );
}
``````
![Captura de Pantalla 2024-06-25 a las 17 31 40](https://github.com/enchufin/React_exercises/assets/6702744/c1249fa1-f340-4e76-9be1-06d6b6bdbba6)
