



## on server 

### For: robots

mosquitto_sub -h localhost -p 1883 -v  -t '/v1/tenants/+/regions/+/fleets/+/robots/+/pose'

### For: rtk bases

mosquitto_sub -h localhost -p 1883 -v  -t '/v1/tenants/+/regions/+/fleets/+/bases/+/pose'




