# iation

Web: https://cecaspe.github.io/iation/

Cámara para vigilar a la mascota: el ordenador de casa hace de cámara y el móvil la ve y la controla desde fuera.

- **Ordenador**: se activa una vez («Activar iation en este ordenador») y queda conectado esperando órdenes, aunque la cámara esté apagada. Si se recarga la página, se vuelve a activar solo. No muestra la imagen.
- **Móvil**: ve el directo y controla todo: encender/apagar la cámara, elegir cámara, enviar sonido, grabación de vídeo por movimiento (con sensibilidad) y grabación de solo audio cuando hay ruido sin movimiento (con límite de ruido). Se pausa al minimizar para no gastar datos.
- **Grabaciones**: en una carpeta elegida en el ordenador (p. ej. de Google Drive). Vídeo en alta calidad (hasta 8 Mbps, clips de máx. 5 min) y audio (.m4a). No se borra nada automáticamente. Requiere Chrome o Edge en el ordenador.
- **Conexión**: directa entre dispositivos (WebRTC) mediante PeerJS. El acceso se protege con un código secreto aleatorio en el enlace (`#ver-CODIGO`); «Cambiar código» invalida los enlaces anteriores.
- **Retransmisión**: si la red bloquea la conexión directa (habitual con datos móviles), se usa un servidor TURN de Metered (cuenta gratuita). Las credenciales se guardan solo en el navegador del ordenador y viajan dentro del enlace secreto al móvil; no están en este repositorio. Por retransmisión el directo se limita a ~900 kbps y el móvil muestra una estimación del consumo del mes.
