# iation

Web: https://cecaspe.github.io/iation/

Cámara para vigilar a la mascota: el ordenador de casa emite el vídeo y el móvil lo ve desde fuera.

- Conexión directa entre dispositivos (WebRTC) mediante PeerJS; el servidor público de PeerJS solo pone en contacto a los dos dispositivos.
- El acceso se protege con un código secreto aleatorio en el enlace (`#ver-CODIGO`). «Cambiar código» invalida los enlaces anteriores.
