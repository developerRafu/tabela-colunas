# Tabela dinâmica

Tabela responsiva (cards no mobile) com colunas editáveis e checkbox de conclusão na primeira coluna.

Dados persistidos em [`data.json`](./data.json) no repositório.

## GitHub Pages

Site: **https://developerRafu.github.io/tabela-colunas/**

## Salvar alterações no `data.json`

O GitHub Pages é estático; para gravar no repositório a página usa a [GitHub Contents API](https://docs.github.com/en/rest/repos/contents).

1. Abra o site e clique em **Token GitHub**.
2. Crie um **fine-grained PAT** com permissão **Contents: Read and write** apenas neste repositório.
3. Cole o token (fica somente no `sessionStorage` deste navegador).

Sem token, a página carrega `data.json` em modo leitura.

## Desenvolvimento local

```bash
cd tabela-colunas
python3 -m http.server 8080
# http://localhost:8080
```

Para testar escrita local sem API, edite `data.json` direto ou use o site publicado com token.