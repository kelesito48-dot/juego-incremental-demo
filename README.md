# Proyecto 6371 · Acto I (versión de prueba)

Excavar hasta el centro de la Tierra, en 1962, con permiso por triplicado. Para Windows 10 u 11 de 64 bits.

**[Descargar el juego](https://github.com/kelesito48-dot/juego-incremental-demo/releases/latest/download/Proyecto6371_Acto1.zip)**

## Abrirlo

1. Extraiga el `.zip` entero en una carpeta. No lo abra desde dentro del `.zip`.
2. Doble clic en `Proyecto6371.exe`.
   - Si Windows dice «Windows protegió su PC»: **Más información > Ejecutar de todas formas**. Sale porque el juego no tiene firma de empresa.
   - Si pide instalar un componente de Microsoft (Visual C++), acéptelo: solo la primera vez.

## Jugar con más gente

Hace falta [Tailscale](https://tailscale.com/download) abierto y con la sesión iniciada en todos los equipos, y que todo el mundo tenga esta misma versión. Hay 8 plazas; hasta ahora se ha probado con 3.

**Quien abre la partida:** «Nueva expedición», rellene el formulario y «Firmar y abrir la puerta» (o «Continuar» > «Seguir y abrir la puerta»). Ya dentro, pulse Esc: arriba pone «Para entrar aquí:» y la dirección. Désela a los demás.

**Quien se une:** acepte la invitación de Tailscale que le hayan dado, elija «Unirse a otra», rellene su formulario con un nombre distinto al de los demás, pegue la dirección en el recuadro y pulse «Llamar».

Dentro de la partida, la tecla **P** enseña quién está y con qué retraso.

## Si algo falla

- **«No contesta nadie en esa dirección»:** compruebe que Tailscale diga «Connected» en los dos equipos, que la invitación esté aceptada y que quien abre la partida ya esté en el campamento.
- **Va lento:** pulse P. Si las «imágenes por segundo» son pocas, es el equipo: «Carta de ajustes» > calidad Baja. Si los ms pasan de 150, es la conexión.

El `.zip` trae estas mismas instrucciones en `LEEME.txt`, con la lista de teclas. Este repositorio solo contiene la descarga, no el código del juego.
