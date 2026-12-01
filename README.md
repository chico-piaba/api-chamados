# API de Chamados de Suporte

**Estudante:** Rodrigo Lima

## Objetivo

API de chamados de suporte desenvolvida com Flask. Permite cadastrar, listar e consultar chamados por identificador. Os dados ficam em memória (listas e dicionários Python), portanto são apagados quando o servidor é reiniciado.

## Requisitos

- [uv](https://docs.astral.sh/uv/) instalado

## Instalação das dependências

Na pasta do projeto, execute:

```bash
uv sync --locked
```

O comando cria o ambiente virtual `.venv` e instala exatamente as versões registradas no `uv.lock`.

## Execução

```bash
uv run flask --app app run --host=0.0.0.0 --port=5000
```

A aplicação ficará disponível em `http://localhost:5000/` (no Codespaces, pela porta 5000 encaminhada).

> No macOS, a porta 5000 costuma estar ocupada pelo AirPlay Receiver. Nesse caso, use outra porta (por exemplo, `--port=5001`) ou desative o AirPlay Receiver nos Ajustes do Sistema.

## Endpoints

| Método | Rota | Descrição | Sucesso |
|--------|------|-----------|---------|
| GET | `/` | Verifica se a API está em funcionamento | 200 |
| POST | `/chamados` | Cadastra um chamado | 201 |
| GET | `/chamados` | Lista todos os chamados | 200 |
| GET | `/chamados/<id>` | Consulta um chamado pelo identificador | 200 (ou 404) |

Todas as respostas são em JSON (`Content-Type: application/json`).

### GET /

```bash
curl -i http://localhost:5000/
```

```json
{
  "mensagem": "API de chamados em funcionamento"
}
```

### POST /chamados — exemplo de cadastro

```bash
curl -i -X POST http://localhost:5000/chamados \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Impressora sem conexão",
    "descricao": "A impressora do laboratório não aparece na rede.",
    "solicitante": "Ana",
    "prioridade": "media"
  }'
```

Resposta (`201 Created`): o chamado criado, com `id` gerado automaticamente e `status` inicial `aberto`.

```json
{
  "id": 1,
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media",
  "status": "aberto"
}
```

### GET /chamados

```bash
curl -i http://localhost:5000/chamados
```

Resposta (`200 OK`): array com todos os chamados cadastrados. Sem chamados, retorna `[]`.

### GET /chamados/{id}

```bash
curl -i http://localhost:5000/chamados/1
```

Resposta (`200 OK`): os dados do chamado com o `id` informado.

Se o chamado não existir (`404 Not Found`):

```json
{
  "mensagem": "Chamado não encontrado"
}
```
