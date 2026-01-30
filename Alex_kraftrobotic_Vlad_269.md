Alex_kraftrobotic_Vlad_269

systemctl restart wg-quick@wg0

/opt/kraftrobotics/catmar_ntrip_caster

Check caster

curl -v --max-time 3 http://127.0.0.1:2101/ 2>&1 | head -n 60

docker restart caster_ntrip
