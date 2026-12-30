# Backup, atualização e senha

Todos os comandos rodam na pasta do `compose.yaml`.

## Backup

A pasta `data/` tem tudo: monitores, histórico, conta e token. Pare o Kuma antes de copiar, para o banco não ser copiado no meio de uma gravação.

```bash
mkdir -p backup
docker compose stop
sudo tar -czf backup/kuma-$(date +%F).tar.gz data
docker compose start
sudo chmod 600 backup/kuma-*.tar.gz
```

O arquivo contém segredos. Guarde uma cópia em outro disco e nunca no Git.

## Restaurar

```bash
docker compose down
sudo mv data data-antiga
sudo tar -xzf backup/kuma-AAAA-MM-DD.tar.gz
docker compose up -d
```

Abra o painel e confira os monitores antes de apagar a `data-antiga`.

## Atualizar dentro da versão 2

Faça o backup e depois:

```bash
docker compose pull
docker compose up -d
```

## Da versão 1 para a 2

Se a sua imagem é `louislam/uptime-kuma:1` ou `latest`, você está na versão 1. A passagem converte o banco e não tem volta: só o backup traz a versão antiga.

1. Leia o [guia oficial](https://github.com/louislam/uptime-kuma/wiki/Migration-From-v1-To-v2).
2. Pare com `docker compose down`, sem o `-v`, que apagaria os dados se eles estiverem em um volume do Docker.
3. Copie os dados e confira se a cópia abre.
4. Troque só a imagem para `louislam/uptime-kuma:2`. Mantenha o volume, a pasta e a porta que você já usa.
5. Suba com `docker compose up -d` e acompanhe com `docker compose logs -f`.
6. **Não interrompa a conversão.** Ela pode levar de minutos a horas, conforme o histórico. Se for interrompida, restaure o backup e recomece.

O que muda:

- A cópia pelo painel em JSON acabou. O backup agora é só o da pasta de dados.
- Monitores novos começam com 0 tentativas, ou seja, avisam na primeira falha. Os antigos continuam como estavam.

A versão 3 ainda está em teste (beta) em dezembro de 2026. Para o servidor de casa, fique na 2.

## Esqueci a senha

```bash
docker compose exec uptime-kuma npm run reset-password
```

Ele mostra o usuário e pede a senha nova duas vezes. A senha aparece na tela enquanto você digita. Os monitores e o histórico continuam.

Se o problema for o código de duas etapas:

```bash
docker compose exec uptime-kuma npm run remove-2fa
```
