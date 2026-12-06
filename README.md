# ARES — firmware da malha ESP32

Firmware usado no Projeto Integrador II (UFSM) para o **ARES**, um sistema de pedido de socorro que funciona sem internet. Uma pessoa conecta o celular na rede Wi-Fi aberta de uma ESP32, preenche o pedido numa página simples e a mensagem pula de placa em placa por ESP-NOW até um Gateway, que manda tudo para o servidor do ARES pela internet.

Este README descreve o que foi **implementado e testado** em bancada. O que ficou só no papel está separado no fim, em [O que ficou para depois](#o-que-ficou-para-depois).

---

## Como funciona

```
 Celular (sem internet)
      │  Wi-Fi aberto "ARES-AP-xxxx", página em 192.168.4.1
      ▼
 ┌──────────┐   ESP-NOW   ┌──────────┐   ESP-NOW   ┌──────────┐   Wi-Fi + HTTPS   ┌────────────────────┐
 │  ROUTER  │ ──────────► │  ROUTER  │ ──────────► │ GATEWAY  │ ────────────────► │ api-ares.dorneles  │
 └──────────┘             │ ou RELAY │             └──────────┘   (hotspot da     │ .dev (backend)     │
      ▲                   └──────────┘                  │          base)          └────────────────────┘
      └──────────── confirmação (ACK) volta pela malha ─┘
```

- **Um firmware só.** Todas as placas recebem o mesmo código. O papel de cada uma é escolhido depois, pelo monitor serial, e fica salvo na placa.
- **Inundação (flooding).** Não existe tabela de rotas: cada placa que recebe um SOS repassa para todo mundo em volta. Cada mensagem tem um ID, e a placa que já viu aquele ID não repassa de novo, para não ficar em loop.
- **Confirmação.** Quando o Gateway recebe o SOS, ele manda um ACK de volta pela malha. O Router guarda o pedido na memória e reenvia a cada 4 s até receber o ACK. O celular mostra se o pedido já chegou na base.
- **Rádio.** Canal 6, potência máxima do chip (20 dBm) e modo Long Range (LR) do ESP-NOW ligado em todas as placas.

### Os papéis

| `role` | Papel | O que faz de verdade |
| :---: | :--- | :--- |
| 1 | **GATEWAY** | Conecta no Wi-Fi da base, recebe os SOS da malha, envia para o backend e devolve o ACK. Também manda um heartbeat a cada 20 s com os nós e vizinhos que está vendo. |
| 2 | **ROUTER** | Abre a rede Wi-Fi aberta `ARES-AP-xxxx` com a tela de emergência. Envia os pedidos do celular para a malha e também repassa SOS de outros Routers. |
| 3 | **RELAY** | Só repete os pacotes. É o papel padrão de uma placa nova. |
| 4 | **STORAGE** | Guarda o SOS que recebe e confirma o recebimento. **Não repassa** e ninguém pede para ele devolver as mensagens depois. |

O código ainda aceita `role 5` (MULE, o "drone"), mas esse papel não faz nada na prática. Ele foi pensado para a visão futura descrita no fim.

---

## O teste que foi feito

O fluxo completo foi testado em hardware real em 20/11/2026 e de novo em 27/11/2026, já com a versão de longo alcance.

No teste de 27/11 o pedido feito no celular passou por **Router → Router → Gateway** e chegou ao backend em **menos de 5 segundos**. As placas estavam ligadas por USB nos notebooks do grupo e um dos Routers ficou num power bank, para poder afastar. A base foi o hotspot de um notebook (`ARES_BASE_WIFI`, 2,4 GHz).

Não foram medidos: alcance máximo em campo aberto, autonomia com bateria e redes com muitas placas.

Detalhes do primeiro teste e das correções feitas na época: [docs/TESTE-BANCADA-2026-11-20.md](docs/TESTE-BANCADA-2026-11-20.md) e [docs/MUDANCAS-2026-11-20.md](docs/MUDANCAS-2026-11-20.md). Algumas coisas desses documentos mudaram depois (o canal era 11 e a potência era menor).

---

## Como gravar e configurar

Precisa do [PlatformIO](https://platformio.org/) (pelo VS Code ou pela linha de comando). Há um só ambiente, `ares_node`.

```bash
# 1. Gravar (repetir para cada placa; com várias no USB use --upload-port COMx)
pio run -t upload

# 2. Abrir o monitor serial (no Windows, use o PowerShell)
pio device monitor -b 115200 --echo --filter send_on_enter
```

No monitor serial:

| Comando | Para que serve |
| :--- | :--- |
| `role N` | Troca o papel da placa (1 Gateway, 2 Router, 3 Relay, 4 Storage). Fica salvo. |
| `s` | Mostra o estado da placa: papel, Wi-Fi, canal, URL do backend. |
| `wifi <SSID> <SENHA>` | (Gateway) Muda a rede Wi-Fi da base. |
| `backend <URL>` | (Gateway) Muda o endereço do backend, por exemplo para um servidor local. |
| `scan` | Lista as redes Wi-Fi 2,4 GHz em volta. |
| `hb` | (Gateway) Manda um heartbeat na hora. |

Outra forma de ter um Gateway: **segurar o botão BOOT** por meio segundo com a placa ligada (ou ao ligar). A placa vira Gateway e salva isso.

### Configurar o Gateway

Por padrão o Gateway procura a rede `ARES_BASE_WIFI` com a senha `aresresiliencia2026`. O jeito mais simples é criar um hotspot com esse nome no notebook ou celular, **em 2,4 GHz e no canal 6**. O Gateway avisa no serial se o canal do hotspot for diferente do canal da malha.

Se não conseguir conectar, ele abre a rede `ARES-GATEWAY-SETUP`, onde dá para escolher outra rede pelo navegador em `http://192.168.4.1`. Também dá para usar o comando `wifi`.

Os SOS vão para `https://api-ares.dorneles.dev/api/ares/ingress` e o heartbeat para `/api/ares/heartbeat`. A URL aparece no serial. Se o servidor responder 429 (excesso de requisições), o Gateway pausa os envios por 60 s e depois reenvia o que ficou na fila.

Para testar sem o backend oficial, existe um servidor simples em Python: `python tools/servidor_teste.py` (porta 5026), e no Gateway `backend http://<IP-do-notebook>:5026/api/ares/ingress`.

---

## Como pedir socorro pelo celular

1. Ligue uma placa como **ROUTER** (`role 2`).
2. No celular, conecte na rede aberta `ARES-AP-xxxx` (o final muda de placa para placa).
3. A tela de emergência abre sozinha. Se não abrir, acesse `http://192.168.4.1`.
4. Escolha o que está acontecendo, diga onde você está e quantas pessoas são, e toque em **ENVIAR PEDIDO DE SOCORRO**.
5. Embaixo aparece a lista de pedidos enviados e se cada um já chegou na base.

---

## Dicas de bancada

- **Placa reiniciando sozinha** quase sempre é alimentação: cabo ruim ou porta USB fraca, principalmente com a potência no máximo. Troque o cabo ou ligue num carregador.
- Todas as placas precisam do mesmo canal (`ARES_ESP_NOW_CHANNEL`) e do mesmo `ARES_RADIO_LONG_RANGE`, senão uma não ouve a outra. Os dois ficam em `include/ares_config.h`.
- Existe a branch `versao-alcance-normal` com a versão antiga, sem o modo Long Range.

---

## Estrutura do repositório

```
include/            configurações (ares_config.h), protocolo e páginas HTML do portal
src/main.cpp        papéis, repasse dos pacotes, comandos e loop principal
src/ares_gateway.cpp    Wi-Fi da base, envio HTTP, heartbeat e portal de configuração
src/ares_portal.cpp     tela de emergência do Router
src/ares_radio.cpp      ESP-NOW, canal, potência e Long Range
src/ares_storage.cpp    fila de mensagens guardadas
tools/servidor_teste.py servidor local para testes
docs/               registros do teste de 20/11
legacy/             firmwares antigos (um por placa) da primeira fase do projeto
```

---

## O que ficou para depois

A proposta inicial do ARES era maior do que o que foi construído. Ela previa:

- seis papéis fixos, com duas bordas (uma para vítimas e outra para equipes de resgate);
- um **drone** (data mule) que passaria perto das placas isoladas, buscaria as mensagens guardadas no STORAGE e levaria até a base;
- roteamento por rotas, em vez de inundação;
- envio de ordens da base de volta para as equipes em campo;
- escolha automática do papel de cada placa pelo painel ou pela bateria.

Parte do código dessas ideias ainda está no firmware (o papel MULE, a função de esvaziar o STORAGE, a troca de papel por bateria e por comando de rádio), mas nada disso foi testado e o sistema não depende disso para funcionar.

---

Projeto Integrador II — UFSM, 2026. Pedro Lopes Rodrigues, Júlia Maria Bechaire, Fernando Dorneles da Silva e Marina de Arruda Carilo Loro.
