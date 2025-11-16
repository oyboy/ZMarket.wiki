# Команды для загрузки конфига
curl -X DELETE http://localhost:8075/connectors/reviews-outbox

curl -i -X POST http://localhost:8075/connectors -H  "Content-Type:application/json" -d @reviews-outbox.json

curl http://localhost:8075/connectors