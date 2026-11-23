# Think Light — conteo de vehículos con YOLO en Raspberry Pi 4

Archivos que van **en la Raspberry**. Hay 4 versiones; cada carpeta es independiente y
completa (su propio `conteo4.py`, que es distinto en cada una, y el modelo).

| Carpeta | Se ejecuta | Qué hace |
|---|---|---|
| `final_final/` | `agente.py` (lo instala `instalar_pi.sh`) | YOLO + envío a la laptop y a AWS + **control remoto** desde la laptop y la web |
| `final_aws/` | `conteo4_aws.py` | YOLO + envío al dashboard de AWS |
| `final_laptop/` | `conteo4_laptop.py` | YOLO + envío al programa de la laptop |
| `final_sola/` | `conteo4.py` | Solo YOLO; guarda un CSV por día en `registros/` |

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

## Usar una versión

- **final_final (recomendada):** `cd ~/Think_light_final/final_final && bash instalar_pi.sh`
  (una sola vez). Desde ahí se maneja todo desde la laptop o la web.
- **Las otras, a mano:** `cd ~/Think_light_final/final_aws && python conteo4_aws.py`
  (igual con `final_laptop/conteo4_laptop.py` o `final_sola/conteo4.py`). `Ctrl+C` para parar.

**Una sola versión a la vez.** Antes de probar otra, para el agente:
`sudo systemctl stop conteo4-agente` (o `sudo systemctl disable --now conteo4-agente` para
que no arranque al encender). Si no, habría dos conteos usando la CPU y las mismas cámaras.

Los `.service` de las otras versiones traen rutas de la estructura vieja
(`/home/pi/V_final_.../raspberry`): si los instalas, cambia esas rutas por
`/home/TU_USUARIO/Think_light_final/final_xxx`.

## Actualizar

```bash
cd ~/Think_light_final && git pull
sudo systemctl restart conteo4-agente      # si usas final_final con el agente
```
