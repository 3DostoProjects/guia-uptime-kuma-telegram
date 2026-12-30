# Uptime Kuma com Alertas no Telegram

Guia em português para instalar o Uptime Kuma no servidor de casa e receber uma mensagem no Telegram quando um serviço cai e quando ele volta.

Material aberto e gratuito para consulta, estudo e download. É a minha forma de retribuir o que aprendi com a comunidade open source.

> **O Uptime Kuma não é meu.** O programa é de [Louis Lam e colaboradores](https://github.com/louislam/uptime-kuma), com licença MIT. Meu é este guia, feito a partir do uso no meu laboratório. Veja os [créditos](CREDITOS.md).

## Como funciona

```text
Serviços da casa <--- o Kuma pergunta a cada minuto --- Uptime Kuma
                                                            |
                              um serviço caiu ou voltou     |
Seu celular <------------ Telegram <------------------------+
```

## O que você precisa

- Um computador que fique ligado, com Linux e [Docker](https://docs.docker.com/engine/install/) com o Compose
- Uma conta no Telegram

## 1. Instale

```bash
git clone https://github.com/3DostoProjects/guia-uptime-kuma-telegram.git
cd guia-uptime-kuma-telegram
cp .env.example .env
nano .env                  # coloque o IP do servidor na sua rede
docker compose up -d
docker compose ps          # espere aparecer "healthy"
```

Abra `http://IP-DO-SERVIDOR:3001` em um navegador da mesma rede. No primeiro acesso:

1. Escolha **SQLite**, que é suficiente para uma casa ou um laboratório pequeno.
2. Crie o usuário e uma senha forte.

Faça isso logo depois de instalar: enquanto a conta não existe, quem abrir o painel pode criá-la.

## 2. Ligue o Telegram

1. No Telegram, abra o [@BotFather](https://t.me/BotFather), envie `/newbot` e escolha o nome do bot. Ele responde com o **token**.
2. Abra a conversa com o seu bot e envie qualquer mensagem. Sem isso, o bot não pode escrever para você.
3. No Kuma, vá em **Configurações > Notificações > Configurar Notificação** e escolha **Telegram**.
4. Cole o token e clique em **Obter Automático** para preencher o **Chat ID**.
5. Clique em **Testar**. A mensagem precisa chegar no celular.
6. Marque **Padrão habilitado** e **Aplicar em todos os monitores existentes** e clique em **Salvar**.

Se o Chat ID não for encontrado, envie outra mensagem ao bot e tente de novo.

> **O token é uma senha.** Quem tem o token controla o bot. Digite só no painel do Kuma, nunca em arquivo que vai para o Git, em print ou em chat. Se vazar, envie `/token` ao @BotFather, gere outro e troque no Kuma.

## 3. Crie o primeiro monitor

Clique em **Adicionar novo monitor** e preencha:

| Campo | Comece com | Por quê |
| --- | --- | --- |
| Tipo de Monitor | HTTP(s) | Serve para tudo o que abre no navegador |
| Apelido | O nome do serviço | É o que aparece na mensagem |
| URL | `http://IP-DO-SERVIDOR:PORTA` | `localhost` aqui seria o próprio Kuma |
| Intervalo de Heartbeat | 60 segundos | 30 nos serviços críticos |
| Novas tentativas | 3 | Evita aviso por uma falha de segundos |

Com 60 segundos e 3 tentativas, o aviso chega cerca de 3 a 4 minutos depois da queda. O padrão é 0: avisa na primeira falha.

**Teste de verdade:** pare um serviço que possa ficar fora do ar por alguns minutos, espere a mensagem de queda, ligue de novo e espere a de retorno.

A lista do que vale a pena vigiar está em [docs/o-que-monitorar.md](docs/o-que-monitorar.md).

## Um caso real: o backup do meio-dia

Em 30/12/2026, o backup diário do meu laboratório começou às 12h e deixou os serviços fora do ar por alguns minutos. O Kuma avisou pelo Telegram na hora.

O alerta estava certo. Só que um aviso igual todo dia ensina a gente a ignorar avisos. Para uma parada programada, há duas saídas:

**Avisar o Kuma da parada.** No menu do usuário, abra **Manutenção > Agendar Manutenção**, escolha os monitores que o backup derruba e preencha:

- **Estratégia:** Expressão do Cron
- **Expressão:** `55 11 * * *` (todo dia, às 11h55)
- **Duração:** 30 minutos
- **Fuso horário:** confira se é o seu, senão a janela abre em outra hora

Nesse período o Kuma não avisa. Se ao final um serviço continuar fora, ele avisa. Deixe a janela só um pouco maior que o backup, porque uma queda de verdade nesse horário também fica em silêncio até o fim.

**Vigiar o próprio backup.** Crie um monitor do tipo **Push** com intervalo de `90000` segundos (25 horas). Ele mostra uma URL. Chame essa URL na última linha do script, só quando o backup der certo:

```bash
curl -fsS "http://IP-DO-SERVIDOR:3001/api/push/SEU_CODIGO?status=up&msg=OK"
```

Se um dia o backup não rodar, a chamada não chega e o Kuma avisa. O código dessa URL também é segredo.

## O que o Kuma não vê

Se o servidor inteiro desligar, ou se a internet cair, o Kuma não consegue mandar mensagem. Para cobrir isso, rode um segundo Kuma em outra máquina, de preferência em outra rede, vigiando o primeiro.

## Segurança

- **Deixe o painel na rede de casa.** Não abra a porta 3001 no roteador. Para ver de fora, use uma VPN.
- **Não conte só com o ufw.** As portas publicadas pelo Docker passam por fora dele. Por isso o `compose.yaml` usa um IP definido em `KUMA_IP`, e não todos os endereços da máquina.
- **Cuide da pasta `data/`.** Ela guarda o token e as senhas dos monitores. O `.gitignore` já a deixa de fora, junto com o `.env`.
- **As mensagens passam pelo Telegram.** O texto do erro pode mostrar o IP interno do serviço.

Backup, atualização, passagem da versão 1 para a 2 e senha esquecida estão em [docs/backup-e-atualizacao.md](docs/backup-e-atualizacao.md).

## Licença

MIT para o guia e os exemplos. Veja o arquivo [LICENSE](LICENSE). O Uptime Kuma tem a própria licença, também MIT, e está nos [créditos](CREDITOS.md).

---

**Dostoiewsky Carvalho** | [DostoLab Tecnologia LTDA](https://dostolab.com.br)
