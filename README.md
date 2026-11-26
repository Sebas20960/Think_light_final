# Think Light — conteo de vehículos con YOLO + semáforo con RL en Raspberry Pi 4

Archivos que van **en la Raspberry**. Hay 4 versiones; cada carpeta es independiente y
completa (su propio `conteo4.py`, que es distinto en cada una, y el modelo).

| Carpeta | Se ejecuta | Qué hace |
|---|---|---|
| `final_final/` | `agente.py` (lo instala `instalar_pi.sh`) | YOLO + envío a la laptop y a AWS + **control remoto** desde la laptop y la web |
| `final_aws/` | `conteo4_aws.py` | YOLO + envío al dashboard de AWS |
| `final_laptop/` | `conteo4_laptop.py` | YOLO + envío al programa de la laptop |
| `final_sola/` | `conteo4.py` | Solo YOLO; guarda un CSV por día en `registros/` |

Las 4 traen además el **semáforo con RL** (`semaforo/principal_pi.py`, modelo DDQN) unido al
conteo: `rl_conteos.py` le manda al semáforo, cada segundo, cuántos vehículos hay en cada calle
(TCP `127.0.0.1:5050`, dos procesos en la misma Pi). Si YOLO se cae, el semáforo pasa solo a su
ciclo fijo de respaldo y vuelve al agente cuando regresan los conteos.

El programa de la laptop, el servidor de AWS y la documentación completa están en
[Camara_IP_RASP/RL_CV](https://github.com/Sebas20960/Camara_IP_RASP/tree/main/RL_CV).

## Instalar en la Pi

```bash
git clone https://github.com/Sebas20960/Think_light_final.git ~/Think_light_final
source ~/TU_ENTORNO/bin/activate          # el entorno virtual donde tienes YOLO
pip install -r ~/Think_light_final/final_final/requirements.txt   # sirve para las 4 versiones
```

**Token de AWS** (solo `final_final` y `final_aws`): no está en GitHub a propósito. Créalo
en la Pi con el `PI_TOKEN` que mostró `instalar_aws.sh`:

```bash
echo "TU_TOKEN" > ~/Think_light_final/final_final/token_nube.txt
echo "TU_TOKEN" > ~/Think_light_final/final_aws/token_nube.txt
```

## Instalar el semáforo + conteo como servicios (recomendado)

```bash
cd ~/Think_light_final/final_final        # o final_aws, final_laptop, final_sola
bash instalar_rl.sh
```

Detecta la versión y deja dos servicios que arrancan solos al encender la Pi: el conteo
(`conteo4-agente` en final_final, `conteo4-rl` en las otras, con las rutas correctas) y
`semaforo-rl` (prioridad alta; al detenerlo deja todo en ROJO). Instala `gpiozero` si falta.

- **LEDs:** pines BCM en `semaforo/pi.json` (N: 17/27/22, S: 16/20/21, E: 23/24/25, O: 5/6/13 para
  rojo/ámbar/verde). Para probar en una PC sin LEDs: `python principal_pi.py --sin-hardware --mostrar`.
- **Configuración del conteo para el semáforo:** `rl_zonas.json`: qué cámara mira cada calle,
  zonas de 60 m (se dibujan con `laptop/definir_zonas.py` del otro repo) y
  `"interfaz": true/false` para mostrar o no el semáforo en la laptop, la web y la ventana.
- **Rendimiento:** `conteo4.py` → `TRABAJADORES = 3` (3 redes NCNN de 1 hilo en paralelo).
  En las pruebas de estrés aguantó la carga mucho mejor que una red de 3 hilos (bajo carga, de
  ~1 a ~40 inferencias/s). `1` = como antes.

Ver en vivo: `sudo journalctl -u semaforo-rl -f` · registro de cada corrida en
`semaforo/registros/pi_*.csv`.

## Usar una versión

- **final_final (recomendada):** `cd ~/Think_light_final/final_final && bash instalar_pi.sh`
  (una sola vez). Desde ahí se maneja todo desde la laptop o la web.
- **Las otras, a mano:** `cd ~/Think_light_final/final_aws && python conteo4_aws.py`
  (igual con `final_laptop/conteo4_laptop.py` o `final_sola/conteo4.py`). `Ctrl+C` para parar.

**Una sola versión a la vez.** Antes de probar otra, para el agente:
`sudo systemctl stop conteo4-agente` (o `sudo systemctl disable --now conteo4-agente` para
que no arranque al encender). Si no, habría dos conteos usando la CPU y las mismas cámaras.

Los `.service` sueltos de las otras versiones traen rutas de la estructura vieja
(`/home/pi/V_final_.../raspberry`): mejor usa `bash instalar_rl.sh`, que crea los servicios
con las rutas correctas.

## Actualizar

```bash
cd ~/Think_light_final && git pull
sudo systemctl restart conteo4-agente      # si usas final_final con el agente
sudo systemctl restart semaforo-rl          # el semáforo
```
