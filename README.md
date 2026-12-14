# iation

Web: https://cecaspe.github.io/iation/

Cámara para vigilar a la mascota: el ordenador de casa emite el vídeo y el móvil lo ve desde fuera.

- Conexión directa entre dispositivos (WebRTC) mediante PeerJS; el servidor público de PeerJS solo pone en contacto a los dos dispositivos.
- El acceso se protege con un código secreto aleatorio en el enlace (`#ver-CODIGO`). «Cambiar código» invalida los enlaces anteriores.
- Si la red bloquea la conexión directa (habitual con datos móviles), se puede activar un servidor de retransmisión TURN de Metered (cuenta gratuita). Las credenciales se guardan solo en el navegador del ordenador y viajan dentro del enlace secreto al móvil; no están en este repositorio.
