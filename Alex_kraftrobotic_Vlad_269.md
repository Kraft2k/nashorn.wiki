Alex_kraftrobotic_Vlad_269

systemctl restart wg-quick@wg0

/opt/kraftrobotics/catmar_ntrip_caster

Check caster

curl -v --max-time 3 http://127.0.0.1:2101/ 2>&1 | head -n 60

docker restart caster_ntrip


docker compose up -d --build --force-recreate ntrip_caster

docker compose build --no-cache ntrip_caster

docker logs -f caster_ntrip

cd /opt/kraftrobotics/catmar_ntrip_caster/ntrip_caster/logs

tail -f /opt/kraftrobotics/catmar_ntrip_caster/ntrip_caster/logs/caster.log

tail -f caster.log
