# Cómo funciona

## Archivos

| Archivo | Qué tiene |
|---|---|
| `index.html` | La estructura: la escena 3D, el panel de cuenta regresiva, la explosión y los audios |
| `css/style.css` | Todo el estilo: la bomba isométrica en 3D, el panel rojo y las animaciones de la explosión |
| `prueba.js` | La lógica: abrir la cubierta, la cuenta regresiva, abortar, explotar y reiniciar |
| `sound/alarma.mp3` | Sonido de la alarma durante la cuenta regresiva |
| `sound/explosion.wav` | Sonido de la explosión |

## HTML

- `.scene`: contiene toda la bomba (base, carteles, botón y cubierta).
- `#panel`: el cartel rojo con **WARNING**, el tiempo y el botón **ABORT**.
- `#explosion`: las capas de la explosión (destello, humo, bola de fuego y onda expansiva).
- `#closing`: la capa negra que tapa todo al final.
- `#restart`: la flecha para volver a empezar.
- `#mute`: el botón para silenciar.

## CSS: la bomba en 3D

- **Vista isométrica:** `.scene` está girado con `rotateX(55deg) rotateZ(45deg)` y usa `transform-style: preserve-3d`, así la base se ve como un rombo.
- **Base:** un marco rojo con franjas amarillas y negras hechas con `repeating-linear-gradient`. Dos caras más oscuras le dan grosor.
- **Carteles:** "WARNING: DANGER" y "Codigo Critico" están apoyados en el piso. El de la derecha usa `writing-mode: vertical-rl` para leerse de abajo hacia arriba.
- **Botón rojo:** un cilindro armado con discos apilados con `translateZ`. Cuando se presiona (clase `.pushed`) la tapa roja baja.
- **Cubierta de cristal:** una caja de 5 caras que gira sobre su borde izquierdo con `rotateY(-115deg)` (clase `.opened`).

## CSS: la explosión

Todo se dispara al agregar la clase `.boom` a `#explosion`:

1. **Destello** blanco que se apaga en 0,8 s.
2. **Bola de fuego** que crece y cambia de amarillo a rojo en 3 s.
3. **Onda expansiva**: un anillo que se agranda en 1,2 s.
4. **Chispas**: las crea el JS y cada una vuela en una dirección al azar.
5. **Humo** que sube y se desvanece.
6. La bomba tiembla (`.shake`) y desaparece (`.destroyed`).
7. A los 3 s la pantalla se funde a negro (`#closing.close`).

## JavaScript (`prueba.js`)

| Función | Qué hace |
|---|---|
| `mostrarTiempo()` | Muestra los segundos con formato `00:09` |
| `showCountDown()` | Resta un segundo; al llegar a 0 muestra DETONATE y llama a `explotar()` |
| `explotar()` | Corta la alarma, reproduce la explosión, crea las chispas y activa las animaciones |
| `crearChispas(cantidad)` | Crea las chispas con dirección, distancia y duración al azar |
| `mostrarReinicio()` | Muestra la flecha cuando termina el sonido (o a los 8,5 s si está silenciado) |
| `reiniciar()` | Vuelve todo al estado inicial; la usan ABORT y la flecha |

Para cambiar el tiempo de la cuenta regresiva, modificá `TIEMPO_INICIAL` al principio de `prueba.js`.
