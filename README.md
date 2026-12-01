# API de Chamados de Suporte

**Estudante:** Rodrigo Lima

## Objetivo

Estrutura inicial de uma API de chamados de suporte desenvolvida com Flask, reproduzindo a videoaula "Criando a primeira API com Flask". Nesta etapa, a API possui apenas a rota inicial `GET /`, que confirma que o serviço está em funcionamento.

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

## Rota inicial

Acesse `http://localhost:5000/` pelo navegador ou pelo terminal:

```bash
curl -i http://localhost:5000/
```

Resposta esperada:

- Status: `200 OK`
- Cabeçalho: `Content-Type: application/json`
- Corpo:

```json
{
  "mensagem": "API de chamados em funcionamento"
}
```
