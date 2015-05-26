<h1>Mensajería de Google Cloud Messaging</h1>

En este proyecto se explica cómo configurar un proyecto android para ser usado con su contraparte en el back-end de mensajería. Primero se muestra como hacer el registro de Google Cloud Messagin y posteriormente cómo recibir y enviar mensajes.

<h2>Registrarse a Google Cloud Messaging</h2>

En este paso se considera que ya se hizo el previo registro de un nuevo proyecto en la consola de Google Cloud Messaging.
Como primer paso Debemos implementar en metodo <strong>registrarEnBackground()</strong>, el cual nos realizará el registro.

<pre>
<code>
private  void registrarEnBackground(){
        textoRegistro= (TextView) findViewById(R.id.textoRegistro);
    }
</code>
</pre>