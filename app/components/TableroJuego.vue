<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import * as THREE from 'three'
import { STLLoader } from 'three/examples/jsm/loaders/STLLoader.js'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const contenedor3D = ref(null)

let escena, camara, renderizador, controles, animacionId
let raycaster, raton
let arregloCasillas = [] 
let piezaJugador = null  
let posicionObjetivo = new THREE.Vector3(0, 0, 0) 

onMounted(() => {
  escena = new THREE.Scene()
  escena.background = new THREE.Color(0x1a1a1a) 

  camara = new THREE.PerspectiveCamera(45, contenedor3D.value.clientWidth / contenedor3D.value.clientHeight, 0.1, 1000)
  camara.position.set(0, 40, 60) 

  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(contenedor3D.value.clientWidth, contenedor3D.value.clientHeight)
  renderizador.shadowMap.enabled = true  
  contenedor3D.value.appendChild(renderizador.domElement)

  const luzAmbiental = new THREE.AmbientLight(0xffffff, 0.8)
  escena.add(luzAmbiental)
  
  const luzSol = new THREE.DirectionalLight(0xffffff, 1.2)
  luzSol.position.set(20, 50, 20)
  luzSol.castShadow = true
  escena.add(luzSol)

  const tamañoCasilla = 4 
  const geometriaCasilla = new THREE.PlaneGeometry(tamañoCasilla, tamañoCasilla)
  const materialBlanco = new THREE.MeshStandardMaterial({ color: 0xeeeeee })
  const materialNegro = new THREE.MeshStandardMaterial({ color: 0x333333 })

  for (let fila = 0; fila < 8; fila++) {
    for (let col = 0; col < 8; col++) {
      const esBlanca = (fila + col) % 2 === 0
      const casilla = new THREE.Mesh(geometriaCasilla, esBlanca ? materialBlanco : materialNegro)
      casilla.rotation.x = -Math.PI / 2
      casilla.receiveShadow = true
      casilla.position.x = (col * tamañoCasilla) - 14
      casilla.position.z = (fila * tamañoCasilla) - 14
      casilla.position.y = 0
      escena.add(casilla)
      arregloCasillas.push(casilla) 
    }
  }

  const cargador = new STLLoader()
  cargador.load('/torre.stl', (geometria) => {
    console.log("Archivo STL cargado correctamente");
    
    geometria.center()
    const materialPieza = new THREE.MeshStandardMaterial({ 
      color: 0x3498db, 
      metalness: 0.6, 
      roughness: 0.4 
    })
    
    piezaJugador = new THREE.Mesh(geometria, materialPieza)
    piezaJugador.castShadow = true
    
    piezaJugador.scale.set(0.005, 0.005, 0.005)

    piezaJugador.rotation.x = -Math.PI / 2 

    const primeraCasilla = arregloCasillas[0].position
    piezaJugador.position.set(primeraCasilla.x, 3, primeraCasilla.z)
    
    posicionObjetivo.copy(piezaJugador.position)
    
    escena.add(piezaJugador)
    console.log("Pieza añadida a la escena en:", piezaJugador.position);
  }, 
  (xhr) => {
    console.log((xhr.loaded / xhr.total * 100) + '% cargado');
  },
  (error) => {
    console.error("Error al cargar el STL. Verifica que el nombre sea correcto y esté en la carpeta public:", error);
  })

  raycaster = new THREE.Raycaster()
  raton = new THREE.Vector2()
  renderizador.domElement.addEventListener('pointerdown', alHacerClic)

  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true

  const animar = () => {
    animacionId = requestAnimationFrame(animar)
    controles.update()

    if (piezaJugador) {
      piezaJugador.position.lerp(new THREE.Vector3(posicionObjetivo.x, 3, posicionObjetivo.z), 0.1)
    }

    renderizador.render(escena, camara)
  }
  animar()
})

function alHacerClic(event) {
  const limites = contenedor3D.value.getBoundingClientRect()
  raton.x = ((event.clientX - limites.left) / limites.width) * 2 - 1
  raton.y = -((event.clientY - limites.top) / limites.height) * 2 + 1

  raycaster.setFromCamera(raton, camara)
  const choques = raycaster.intersectObjects(arregloCasillas)

  if (choques.length > 0) {
    const casillaSeleccionada = choques[0].object
    posicionObjetivo.set(casillaSeleccionada.position.x, 3, casillaSeleccionada.position.z)
  }
}

onBeforeUnmount(() => {
  cancelAnimationFrame(animacionId)
  if (renderizador) {
    renderizador.domElement.removeEventListener('pointerdown', alHacerClic)
    renderizador.dispose()
  }
})
</script>

<template>
  <div style="display: flex; flex-direction: column; align-items: center; padding: 20px; color: white;">
    <h2>Ajedrez</h2>
    <p>Haz clic en el tablero para mover la pieza STL.</p>
    <p>Agregar estilos y formato aquí, el ajedrez debe llenar toda la página.</p>
    <div ref="contenedor3D" style="width: 800px; height: 500px; border-radius: 12px; border: 2px solid #444; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.7);"></div>
  </div>
</template>