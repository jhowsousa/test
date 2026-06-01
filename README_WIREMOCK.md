# Como Rodar o WireMock - Google Reseller API

Este pacote contém tudo o que você precisa para rodar um servidor de mock local e testar sua integração.

## Pré-requisitos
- Docker e Docker Compose instalados.
- Python 3 (para rodar o script de teste).

## Passo a Passo

1. **Subir o Servidor:**
   No diretório onde você extraiu os arquivos, execute:
   ```bash
   docker-compose up -d
   ```
   O WireMock estará disponível em `http://localhost:8080`.

2. **Validar os Mocks:**
   Você pode usar o script Python fornecido para verificar se os endpoints estão respondendo corretamente:
   ```bash
   pip install requests
   python test_wiremock.py
   ```

3. **Acessar a Interface do WireMock:**
   Abra no seu navegador: `http://localhost:8080/__admin/webapp` para visualizar e gerenciar todos os mapeamentos carregados.

## Estrutura de Arquivos
- `wiremock/mappings/`: Contém as regras de correspondência (request).
- `wiremock/__files/`: Contém os corpos das respostas (response JSON).
- `docker-compose.yml`: Configuração do container.
- `test_wiremock.py`: Script de validação.
