<template>
<div class="contenedor card text-bg-primary bg-success p-2 text-dark bg-opacity-25 ">
<h1 class="animate_animate animate__zoomOutDown "> bienvenido a mi practica</h1>
<!--    cra tu acatividad                  -->
<input  input class="form-control" v-model="nombre" placeholder="escribe tu nombre"/>
<p v-if="nombre" class="h1 d-inline-flex focus-ring focus-ring-primary py-1 px-2 text-decoration-none border rounded-2 ">hola, {{nombre}} </p>

<img  :src="imagenURL" alt="imagen" width="200"/>
<!--@click para mostrar mensaje -->

  <button @click="mostrarMensaje = true" class="btn btn-outline-primary" >mostar Mensaje </button>
  
  <p  v-if="mostrarMensaje">este es un mensaje mostrado con v-if y @click </p>

  <!--v-for para lista-->
  <h3 class="animate_animate animate__fadeOutBottomLeft">frutas favoritas</h3>
  <ul>
  <li class="list-group list-group-item" v-for="(fruta, index) in frutas" :key="index" >{{fruta}}</li><!--fruta: es el valor de cada elemento del index_ es el numero de posision del elemnto en el areglo-->
  </ul>
  </div>
  </template>

  <script>

   export default {
      name: 'App',
      data() { 
  return{
    nombre: '',
    imagenURL:'https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.elsiglodedurango.com.mx%2Fnoticia%2F2020%2Facusan-anomalias-en-universidad-tecnologica-del-mezquital.html&psig=AOvVaw3Xda8gDVGrnphoQNojbwn4&ust=1749749557796000&source=images&cd=vfe&opi=89978449&ved=0CBQQjRxqFwoTCNDQhKbz6Y0DFQAAAAAdAAAAABAE',
    
    mostrarMensaje: false,
    frutas: ['Manzana', 'Banana', 'Fresa','Naranja']
     };
  }
  }

  </script>
 
<style>
  body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
  }
  .contenedor { 
    display:  flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding: 48px;

  }
  input{
    margin-bottom: 10px;
    padding: 8px;
    width: 250px;

  }
  button {
    margin-top: 10px;
    padding: 8px;
    cursor: pointer;
    
  }

</style>
