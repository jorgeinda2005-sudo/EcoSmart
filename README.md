Necesitas Python 3.10 o posterior. No requiere instalar paquetes.

1. Abre PowerShell en esta carpeta.
2. Ejecuta python server.py (en Windows también puede ser py server.py).
3. Abre http://localhost:8000.
4. Crea una cuenta. Al iniciar, el programa crea ecosmart.db en la carpeta del proyecto.

Para activar el análisis de sugerencias con OpenAI, agrega tu clave en `.env` (el archivo está excluido de Git y el servidor lo carga al iniciar). Puedes copiar `.env.example` como punto de partida. Opcionalmente define `OPENAI_MODEL` (por defecto `gpt-4o-mini`). También puedes definir `OPENAI_API_KEY` directamente en el entorno del proceso.

    python server.py

No escribas una clave real en `.env.example` ni la subas al repositorio. Si una clave se expuso alguna vez, revócala y genera otra.

La IA analiza las lecturas que superan el límite configurado del equipo. Si la clave falta o el servicio no responde, la aplicación usa una sugerencia local basada en el nombre, el tipo y el límite del equipo. En el formulario, al elegir “Otro” se pide especificar el tipo (por ejemplo, bomba de agua o computadora).

Cada equipo también guarda su perfil de alimentación: 127 V, 220 V, dual 127/220 V o personalizado. Los rangos iniciales son 110–135 V para 127 V y 200–240 V para 220 V; el perfil dual acepta ambos intervalos. Usa “Sugerir parámetros con IA” para obtener un límite de potencia inicial; puedes editarlo y conviene confirmar potencia y alimentación con la placa o el manual antes de guardar. Los equipos existentes conservan sus rangos previos hasta que los edites.

El botón flotante de chat en la esquina inferior derecha abre el asistente. Puedes preguntar sobre ahorro energético, los equipos registrados y sus lecturas recientes, además de dudas generales. Para personalizar las respuestas, el servidor envía a OpenAI los datos de consumo del usuario autenticado y el historial reciente de conversación.

Ejemplo del cuerpo JSON esperado:

    {
      "voltage_v": 127.2,
      "current_a": 1.8,
      "power_w": 218.5,
      "energy_kwh": 0.042,
      "frequency_hz": 60.0,
      "power_factor": 0.96
    }
