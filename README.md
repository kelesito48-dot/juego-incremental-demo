# Proyecto 6371 · Actos I y II (versión de prueba 0.6)

Excavar hasta el centro de la Tierra, en 1962, con permiso por triplicado. Para Windows 10 u 11 de 64 bits.

**[Descargar el juego](https://github.com/kelesito48-dot/juego-incremental-demo/releases/latest/download/Proyecto6371_Acto1.zip)**

## Abrirlo

1. Extraiga el `.zip` entero en una carpeta nueva. No lo abra desde dentro del `.zip` ni encima de una versión anterior.
2. Doble clic en `JUGAR.bat`. La partida se guarda en la carpeta `Partida`, al lado.
   - Si Windows dice «Windows protegió su PC»: **Más información > Ejecutar de todas formas**. Sale porque el juego no tiene firma de empresa.
   - Si pide instalar un componente de Microsoft (Visual C++), acéptelo: solo la primera vez.

## Jugar con más gente

Hace falta [Tailscale](https://tailscale.com/download) abierto y con la sesión iniciada en todos los equipos, y que todo el mundo tenga esta misma versión. Hay 8 plazas; la 0.3 se probó con 3 por Tailscale; la 0.6, de momento, solo con varias copias en un mismo equipo.

**Quien abre la partida:** «Nueva expedición» > «Empezar con gente», rellene el formulario y «Firmar y abrir la puerta». Se abre una sala de espera junto a la hoguera: pulse «Copiar» y dé la dirección a los demás. Cuando estén todos, «Empezar la expedición»: la presentación se ve a la vez en todos los equipos. Solo quien abre la partida puede saltarla (mantener Espacio), y la salta para todos.

La primera vez, Windows pregunta por el cortafuegos: **Permitir**. Si se cancela, nadie podrá entrar.

Si ya tiene partida, «Continuar» > «Seguir y abrir la puerta»: se entra sin sala ni presentación, y la dirección sale al pulsar Esc.

**Quien se une:** acepte la invitación de Tailscale que le hayan dado, elija «Unirse a otra», rellene su formulario con un nombre distinto al de los demás, pegue la dirección en el recuadro y pulse «Llamar».

Dentro de la partida, la tecla **P** enseña quién está y con qué retraso.

## Si algo falla

- **«No contesta nadie en esa dirección»:** compruebe que Tailscale diga «Connected» en los dos equipos, que la invitación esté aceptada y que quien abre la partida ya esté en la sala de espera o jugando.
- **«Esa expedición usa otra versión del juego», o se queda en «Llamando…»:** descárguenlo de nuevo todos, del enlace de arriba.
- **Va lento:** pulse P. Si las «imágenes por segundo» son pocas, es el equipo: «Carta de ajustes» > calidad Baja. Si los ms pasan de 150, es la conexión.

El `.zip` trae estas mismas instrucciones en `LEEME.txt`, con la lista de teclas. Este repositorio solo contiene la descarga, no el código del juego.
