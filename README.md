# iation

Web: https://cecaspe.github.io/iation/

Cámara para vigilar a la mascota: el ordenador de casa emite el vídeo y el móvil lo ve desde fuera.

- Conexión directa entre dispositivos (WebRTC) mediante PeerJS; el servidor público de PeerJS solo pone en contacto a los dos dispositivos.
- El acceso se protege con un código secreto aleatorio en el enlace (`#ver-CODIGO`). «Cambiar código» invalida los enlaces anteriores.
- Grabación por movimiento: compara fotogramas en el navegador del ordenador y, al detectar movimiento, graba en alta calidad (hasta 8 Mbps, clips de máx. 5 min) en una carpeta elegida (p. ej. de Google Drive). Requiere Chrome o Edge. No borra nada automáticamente.
- El ordenador no muestra la imagen (solo estado y controles); se ve desde el móvil.
- Ahorro de datos: si el directo pasa por la retransmisión, la calidad del directo se limita a ~900 kbps. El móvil muestra una estimación del consumo del mes.
- Si la red bloquea la conexión directa (habitual con datos móviles), se puede activar un servidor de retransmisión TURN de Metered (cuenta gratuita). Las credenciales se guardan solo en el navegador del ordenador y viajan dentro del enlace secreto al móvil; no están en este repositorio.
