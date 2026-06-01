# Exemplos de Chamadas CURL - Google Reseller API (WireMock Local)

Abaixo estão exemplos de comandos `curl` para interagir com o servidor WireMock local (`http://localhost:8080`). Estes exemplos funcionam com o mock servidor rodando via Docker Compose.

> **Nota:** 
> - Certifique-se de que o WireMock está rodando com `docker-compose up -d` antes de executar os comandos.
> - Todos os exemplos abaixo usam dados reais de SKU e configurações do Brasil (BR).

## 1. Listar Produtos
Retorna os produtos disponíveis com SKUs reais.
```bash
curl -X GET http://localhost:8080/v1/partners/p1/products
```

## 2. Gerar Sessão de Usuário (Signup Link)
Gera o link para o qual o parceiro deve redirecionar o usuário para completar o cadastro.
```bash
curl -X POST http://localhost:8080/v1/partners/p1/userSessions:generate -H 'Content-Type: application/json' -d '{"intentPayload": {"createIntent": {"subscription": {"lineItems": [{"product": "partners/p1/products/google_one_br_100gb"}], "partnerUserToken": "user_123_br", "serviceLocation": {"regionCode": "BR"}}, "subscriptionId": "sub_br_123"}}}'
```

## 3. Criar Assinatura (Real SKU)
Cria uma assinatura com SKU real em português/Brasil.
```bash
curl -X POST http://localhost:8080/v1/partners/p1/subscriptions?subscriptionId=sub_real_123 -H "Content-Type: application/json" -d "{\"lineItems\": [{\"product\": \"partners/p1/products/google_one_br_100gb\"}], \"partnerUserToken\": \"user_br_real\", \"serviceLocation\": {\"regionCode\": \"BR\", \"postalCode\": \"01310-100\"}}"
```

## 4. Consultar Assinatura
Obtém os detalhes e o estado atual de uma assinatura.
```bash
curl -X GET http://localhost:8080/v1/partners/p1/subscriptions/sub_123
```

## 5. Cancelar Assinatura
Cancela a assinatura imediatamente ou ao final do ciclo.
```bash
curl -X POST http://localhost:8080/v1/partners/p1/subscriptions/sub_br_123:cancel -H 'Content-Type: application/json' -d '{"cancellationReason": "CANCELLATION_REASON_REMORSE", "cancelImmediately": true}'
```

## 6. Suspender Assinatura
Suspende temporariamente o acesso do usuário.
```bash
curl -X POST http://localhost:8080/v1/partners/p1/subscriptions/sub_123:suspend -H 'Content-Type: application/json' -d '{}'
```

## 7. Reativar Assinatura (Resume)
Retoma uma assinatura que estava suspensa.
```bash
curl -X POST http://localhost:8080/v1/partners/p1/subscriptions/sub_123:resume -H 'Content-Type: application/json' -d '{}'
```

## 8. OAuth2 - Gerar Token
Autenticação para obter token de acesso.
```bash
curl -X POST http://localhost:8080/oauth2/v4/token -H 'Content-Type: application/json' -d '{"grant_type": "client_credentials", "client_id": "test", "client_secret": "test"}'
```
