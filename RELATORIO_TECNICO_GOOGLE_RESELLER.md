# Relatório Técnico: Google Reseller API - Brasil e Criptografia

Este relatório detalha as descobertas sobre o tratamento de dados criptografados e as adaptações necessárias para o mercado brasileiro na integração com a API Google Payments Reseller Subscription.

## 1. Criptografia e Segurança de Dados

A Google utiliza diferentes camadas de segurança dependendo do fluxo de integração. Com base na análise da documentação de referência:

### a) Pub/Sub (Notificações Outbound)
Nas notificações enviadas pela Google via Cloud Pub/Sub, o campo `data` do recurso é sempre enviado em formato **JSON base64-encoded**. 
- **O que decriptar:** Embora o termo "criptografia" seja usado coloquialmente, no Pub/Sub padrão trata-se de codificação Base64. O parceiro deve decodificar o Base64 para obter o JSON da `Subscription` ou `PurchaseOrder`.
- **Segurança Adicional:** A Google recomenda o uso de **Mutual TLS (mTLS)** para autenticação de servidor para servidor, garantindo que apenas a Google possa enviar notificações para o seu endpoint e vice-versa.

### b) Dados Sensíveis (Padrão JWE/JWS)
Em fluxos específicos de pagamentos (como Google Pay ou bundles complexos), a Google pode enviar payloads assinados ou criptografados usando o padrão **JSON Web Encryption (JWE)**.
- Se a sua integração envolver a recepção de dados de cartão ou tokens de usuário altamente sensíveis, a Google fornecerá uma chave pública para que você possa descriptografar os dados usando sua chave privada correspondente, previamente configurada no Console de Parceiro da Google.

## 2. Adaptações para o Mercado Brasileiro (BR)

Para que os mocks sejam consistentes com o uso no Brasil, os seguintes ajustes foram aplicados:

| Atributo | Valor Brasil (BR) | Descrição |
| :--- | :--- | :--- |
| **Moeda** | `BRL` | Todas as transações e preços devem usar Reais. |
| **Idioma** | `pt-BR` | Descrições de produtos e mensagens para o usuário. |
| **Região** | `BR` | Campo `regionCode` no objeto `serviceLocation`. |
| **Preços** | Micros (ex: 6990000) | Representação de R$ 6,99 na API (valor * 1.000.000). |
| **CEP** | `01310-100` | Exemplo de formato de código postal brasileiro. |

## 3. Estrutura dos Mocks Atualizados

Os novos mocks no pacote `google_reseller_wiremock_br.zip` incluem:
- **`create_subscription_br`**: Exemplo completo de criação de assinatura em SP/Brasil.
- **`generate_user_session_br`**: Inclui um campo simulado `encryptedUserData` para testes de decodificação.
- **`list_products_br`**: Retorna produtos com títulos em Português e preços em BRL.
- **`pubsub_notification_br`**: Simula uma mensagem do Pub/Sub com payload em Base64 pronto para decodificação.

---
**Recomendação de Arquitetura:**
Como você está construindo um adaptador, a recomendação é seguir uma **Arquitetura Hexagonal** usando **Kotlin**. Utilize uma fila (Topic/Queue) para processar as notificações do Pub/Sub de forma resiliente, garantindo que falhas na decodificação ou processamento não causem perda de dados (DLQ).
