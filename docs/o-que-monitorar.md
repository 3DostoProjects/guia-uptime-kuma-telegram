# O que monitorar

Uma lista de partida para um servidor de casa. Use só o que você tem e troque `SERVIDOR` pelo IP da sua máquina. As portas são as mais comuns de cada programa: confira as suas.

## Páginas e APIs (tipo HTTP(s))

| Serviço | Endereço | Observação |
| --- | --- | --- |
| Portainer | `https://SERVIDOR:9443` | Certificado próprio: marque **Ignorar erros TLS/SSL** |
| Nginx Proxy Manager | `http://SERVIDOR:81` | Painel. Crie outro monitor para um site que passa por ele |
| Node-RED | `http://SERVIDOR:1880` | |
| Grafana | `http://SERVIDOR:3000/api/health` | Endereço próprio para checagem |
| Gitea | `http://SERVIDOR:3000/api/healthz` | Usa a mesma porta do Grafana: um dos dois precisa mudar |
| InfluxDB 1.x | `http://SERVIDOR:8086/ping` | Responde 204, que o Kuma aceita como certo |
| File Browser | `http://SERVIDOR:8080` | |

## Serviços sem página (tipo TCP Port)

| Serviço | Porta |
| --- | --- |
| SSH do servidor | 22 |
| Mosquitto (MQTT) | 1883 |
| Samba | 445 |
| Git por SSH no Gitea | 2222 |

O teste de TCP só diz que a porta atende. Para o MQTT, o tipo **MQTT** vai além e confere uma mensagem em um tópico.

## Tarefas que rodam sozinhas (tipo Push)

| Tarefa | Intervalo | Quando chama a URL |
| --- | --- | --- |
| Backup diário | 90000 s (25 h) | No fim, se deu certo |
| Script a cada 5 minutos | 600 s | No fim de cada rodada |

## Equipamentos (tipo Ping)

- O roteador
- Um endereço na internet: se ele cai junto com vários serviços, o problema é a conexão

## Quanto esperar antes do aviso

| Tipo de serviço | Intervalo | Novas tentativas |
| --- | --- | --- |
| Crítico | 30 s | 3 |
| Comum | 60 s | 3 |
| Pouco usado | 300 s | 2 |

Comece com poucos monitores. Cada um precisa ter uma resposta para a pergunta "o que eu faço se isso cair?".

## Container Docker

O tipo **Container Docker** pede acesso ao `docker.sock`, e esse acesso dá controle total sobre o Docker do servidor. Prefira HTTP ou TCP, que mostram se o serviço responde de fato. O `compose.yaml` deste guia não dá esse acesso.
