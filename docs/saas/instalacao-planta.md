# Instalação na planta do cliente (Vortex Historian SaaS)

Este guia coloca uma planta para enviar dados ao Vortex Historian SaaS. Na planta ficam só o `VortexCollector.exe` e
um RabbitMQ local com o plugin Shovel. A arquitetura está descrita em [Arquitetura SaaS](arquitetura.md).

!!! info "Resumo"

    1. Confirmar com a TI do cliente a rede e o host (checklist).
    2. Na plataforma: cadastrar coletor, gateway, equipamento e tags e gerar a credencial do Collector.
    3. Na planta: instalar Erlang e RabbitMQ e ligar o plugin Shovel.
    4. Criar um Shovel por coletor, da fila local para o vhost do cliente na nuvem.
    5. Configurar e iniciar o `VortexCollector.exe`.
    6. Verificar os dados chegando na plataforma.

## 1. Checklist de rede e host

Envie à TI do cliente antes da visita e só agende a instalação com todos os itens confirmados.

| # | Item | Como confirmar na planta |
|---|---|---|
| 1 | Saída TCP para a API da plataforma (endereço e porta informados pela Veter) | `Test-NetConnection <host-da-plataforma> -Port <porta-da-api>` |
| 2 | Saída TCP **5671** para o broker da plataforma (AMQPS) | `Test-NetConnection <host-do-broker> -Port 5671` |
| 3 | **IP público de saída da planta** informado à Veter. A porta 5671 da plataforma só aceita IPs liberados | A Veter confirma a liberação antes da visita |
| 4 | Sem proxy com inspeção TLS no destino 5671 | O Shovel fica em `starting` com erro de TLS se houver inspeção |
| 5 | Relógio sincronizado (NTP) | `w32tm /query /status`: diferença abaixo de 1 s |
| 6 | Host Windows x64 com acesso ao servidor OPC da planta, ligado 24 h | Inventário com a TI |
| 7 | Disco livre para a fila local durante quedas de internet | Estime pontos por segundo x tempo máximo de queda aceito |
| 8 | Conta de administrador local para instalar o RabbitMQ | Presença de alguém da TI na instalação |

A planta só faz conexões de saída. Nenhuma porta de entrada precisa ser aberta no firewall da planta.

## 2. Preparação na plataforma

Feito pelo administrador da organização (TenantAdmin) na interface web da plataforma.

1. **Cadastre** coletor, gateway, equipamento e tags. O nome do coletor será o nome da fila na planta e na nuvem;
   anote-o exatamente como foi cadastrado.
2. Na tela **Organização**, no cartão **Credencial do Collector**, gere a credencial. A tela mostra o endereço do
   broker, o vhost (`vortex_tenant_<tenant>`), o usuário (`collector_<tenant>`) e a senha.
3. Peça à Veter o **certificado da CA** do broker (`ca.crt`), usado pelo Shovel para validar o servidor.

!!! warning "Uma credencial por organização"

    Cada organização tem uma única credencial do Collector. **Trocar a senha** invalida a anterior no broker na hora
    e derruba os Shovels de todas as plantas da organização até que sejam atualizados com a nova senha.

## 3. RabbitMQ na planta

Instale o Erlang/OTP 27 e o RabbitMQ 4.0.9 (PowerShell como administrador):

```powershell
choco install erlang
choco install rabbitmq --version=4.0.9
```

Ou instale manualmente o Erlang/OTP 27 (<https://www.erlang.org/downloads>) e depois o
`rabbitmq-server-4.0.9.exe` (<https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.0.9>).

Adicione `C:\Program Files\RabbitMQ Server\rabbitmq_server-4.0.9\sbin` ao `PATH` do sistema, abra um novo terminal
como administrador e ligue os plugins:

```powershell
rabbitmq-plugins enable rabbitmq_management rabbitmq_shovel rabbitmq_shovel_management
Restart-Service RabbitMQ
```

Crie o usuário que o Collector usará para publicar na fila local:

```powershell
rabbitmqctl add_user collector '<senha forte>'
rabbitmqctl set_permissions -p / collector ".*" ".*" ".*"
```

Copie o certificado da CA recebido no passo 2 para `C:\ProgramData\VortexShovel\ca.crt`.

## 4. Shovel por coletor

O Shovel é uma regra dentro do RabbitMQ da planta que tira as mensagens da fila local do coletor e as entrega na fila
de mesmo nome, no vhost da organização, no broker da plataforma. Crie um Shovel para cada coletor desta planta.

No painel do RabbitMQ local (<http://localhost:15672>), em **Admin > Shovel Management > Add a new shovel**:

| Campo | Valor |
|---|---|
| Name | `vortex-<nome do coletor>` |
| Source | AMQP 0.9.1, URI `amqp://`, tipo Queue, fila = nome do coletor |
| Destination | AMQP 0.9.1, URI abaixo, tipo Queue, fila = nome do coletor |
| Acknowledgement mode | On confirm |
| Reconnect delay | 5 s |

URI de destino:

```text
amqps://collector_<tenant>:<senha>@<host-do-broker>:5671/vortex_tenant_<tenant>?cacertfile=C:/ProgramData/VortexShovel/ca.crt&verify=verify_peer
```

- `amqp://` sem host na origem significa o próprio RabbitMQ local.
- Use o host, o vhost, o usuário e a senha do cartão Credencial do Collector. A porta é sempre **5671** (AMQPS),
  mesmo que o cartão mostre outra. Caracteres especiais na senha precisam ser codificados em URL
  (por exemplo `@` vira `%40`).
- Se o broker for acessado por nome DNS, acrescente `&server_name_indication=<nome>` à URI.
- **On confirm** só retira a mensagem da planta depois que o broker da plataforma confirma o recebimento.

Em **Admin > Shovel Status**, o Shovel deve aparecer como `running`. Se ficar em `starting` ou `terminated`, veja a
seção de problemas.

!!! note "Shovel automático"

    Uma versão futura do Collector vai buscar o destino na API e criar e manter os Shovels sozinha. Até lá, o Shovel
    é criado à mão, e uma troca de senha da credencial exige editar a URI de destino de cada Shovel.

## 5. Configurar o Vortex Collector

Copie o `VortexCollector.exe` para uma pasta fixa (por exemplo `C:\Vortex\Collector\`) e abra-o. Ele não precisa de
instalação do .NET.

| Grupo | Campo | Valor no SaaS |
|---|---|---|
| API do vortex_server | URL | Endereço da API da plataforma, informado pela Veter |
| | Usuário e senha | Um usuário da organização na plataforma |
| RabbitMQ | Endereço e porta | `127.0.0.1` e `5672` (o RabbitMQ **local**) |
| | Virtual host | `/` |
| | Usuário e senha | O usuário local criado no passo 3 |
| OPC DA | Servidor | Servidor OPC da planta |

1. Clique em **Testar conexões**: a API e o RabbitMQ devem aparecer como OK.
2. Clique em **Iniciar coleta**.

O Collector publica no RabbitMQ local, nunca direto na nuvem. A credencial `collector_<tenant>` fica só no Shovel.

## 6. Verificação

| Onde | Resultado esperado |
|---|---|
| Painel do RabbitMQ local, aba Queues | A fila do coletor recebe mensagens e fica perto de zero (o Shovel a esvazia) |
| Painel do RabbitMQ local, Shovel Status | `running` para cada coletor |
| Interface da plataforma | Valores das tags chegando com o horário da leitura |

Se a internet cair, a fila local cresce e o Shovel volta a esvaziá-la quando a conexão retornar, sem perda.

## 7. Problemas conhecidos

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Shovel em `starting` com timeout | Porta 5671 bloqueada na saída da planta ou IP de saída não liberado na plataforma | Itens 2 e 3 do checklist. Se o IP público da planta mudou, informe o novo à Veter |
| Shovel em `starting` com erro de certificado | `ca.crt` errado ou proxy com inspeção TLS | Confira o arquivo da CA e o item 4 do checklist |
| Shovel em `starting` com `ACCESS_REFUSED` | Senha trocada na plataforma ou vhost errado na URI | Atualize a URI de destino com os dados atuais do cartão Credencial do Collector |
| Fila local cresce e não há Shovel `running` | Shovel não criado para esse coletor ou nome da fila diferente do cadastro | Crie o Shovel com o nome exato do coletor |
| Collector não lista tags | Usuário da API sem acesso à organização ou coletor de outra organização | Confira o usuário e o coletor escolhido |
| Valores de algumas tags não aparecem | Limite de tags da licença atingido | Fale com a Veter sobre o plano |

## 8. Desinstalação

1. Pare a coleta no `VortexCollector.exe`.
2. Espere a fila local do coletor zerar no painel do RabbitMQ, para não perder leituras ainda não enviadas.
3. Apague o Shovel em **Admin > Shovel Management** e, se não houver outro uso, desinstale o RabbitMQ.
4. Se a planta não for mais usada, remova o coletor no cadastro da plataforma.
