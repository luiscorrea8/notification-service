# notification-service
curl http://localhost:8090/api/notifications
curl http://localhost:8090/api/notifications/1
curl -X POST http://localhost:8090/api/notifications -H "Content-Type: application/json" -d '{"customerId":"CUS001","channel":"EMAIL","subject":"Deposit","message":"Deposit successful","status":"SENT"}'
curl -X DELETE http://localhost:8090/api/notifications/1
