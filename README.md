
# Documento Técnico de Arquitetura IoT & Nuvem AWS

**Projeto**: Arquitetura de Monitoramento e Automação Industrial
**Autores**: Nícolas Oliveira Carvalho Da Silva & Integrante da Dupla
**Data**: Agosto / 2026
**Ambiente / Provider**: Amazon Web Services (AWS)

---

## Tópico 1: Hospedagem do Node-RED (IaaS vs. Containers)

### 1.1 Sugestão de Arquitetura de Hospedagem

Sugerimos uma abordagem **híbrida de IaaS com Conteinerização**: rodar o **Node-RED dentro de um container Docker hospedado em uma instância virtual AWS EC2**.

Essa combinação traz os seguintes benefícios:

- **Isolamento e Portabilidade**: O container encapsula a runtime Node.js e todas as dependências de nós do Node-RED. Caso seja necessário migrar de servidor ou subir ambientes adicionais (homologação/produção), basta executar o container a partir do mesmo `Dockerfile` ou imagem da Docker Hub.
- **Gerenciamento Simplificado**: O ciclo de vida da aplicação (iniciar, parar, atualizar) é feito via Docker Engine sem poluir o sistema operacional da máquina virtual.

### 1.2 Escolha da Instância EC2 e Sistema Operacional (AMI)

- **Tipo de Instância EC2**: **`t3.small`** (2 vCPUs, 2 GiB RAM) para ambiente de produção/piloto industrial (ou **`t3.micro`** com 1 GiB RAM para validação inicial de PoC no AWS Free Tier).
  - *Justificativa de Custo e Recursos*: O Node-RED roda sobre Node.js, que possui um consumo leve de CPU em estado ocioso, mas exige memória estável ao manipular múltiplos fluxos simultâneos, conversões de mensagens JSON e renderização de dashboards em tempo real. A instância `t3.small` oferece 2 GiB de memória RAM, prevenindo erros de estouro de memória (*Out-Of-Memory / OOM*) durante picos de comunicação com o chão de fábrica, mantendo um custo extremamente reduzido (~US$ 0,0208/hora na região `us-east-1` ou ~US$ 0,029/hora em `sa-east-1`).
- **Sistema Operacional (AMI)**: **Ubuntu Server 24.04 LTS (64-bit x86)** ou **Amazon Linux 2023**.
  - *Justificativa*: Sistemas estáveis, com suporte de longo prazo (*Long Term Support*), compatibilidade nativa e otimizada com os drivers de armazenamento Amazon EBS e repositórios oficiais do Docker Engine.

### 1.3 Garantia de Persistência dos Fluxos (Docker Volumes + Amazon EBS)

Por padrão, a camada de escrita de um container Docker é **efêmera**: se o container for atualizado, removido ou recriado, todos os fluxos (`flows.json`), credenciais e nós instalados dentro do diretório `/data` seriam perdidos.

Para garantir persistência total, utiliza-se o mapeamento de **Docker Volumes associado ao armazenamento de bloco Amazon EBS (Elastic Block Store)** da EC2:

1. O volume EBS (ex: formato `gp3`) permanece anexado à instância EC2 e montado no sistema operacional hospedeiro no diretório `/var/lib/node-red-data`.
2. Ao inicializar o container Docker, mapeia-se esse diretório para a pasta interna `/data` do Node-RED:

```bash
docker run -d \
  --name nodered_industrial \
  --restart unless-stopped \
  -p 1880:1880 \
  -v /var/lib/node-red-data:/data \
  nodered/node-red:latest
```

**Resultado de Persistência**: Qualquer alteração efetuada nos fluxos pelo editor visual é gravada diretamente no EBS da AWS. Mesmo que o container do Node-RED seja destruído ou atualizado para uma nova versão, o novo container lerá a mesma pasta `/data`, preservando todos os fluxos e configurações sem perdas.

---

## Tópico 2: Broker MQTT na AWS (IaaS vs. PaaS)

### 2.1 Quadro Comparativo

| Critério de Comparação           | Opção A: IaaS (Eclipse Mosquitto na EC2)                        | Opção B: PaaS (AWS IoT Core Nativo)                      |
| :---------------------------------- | :---------------------------------------------------------------- | :--------------------------------------------------------- |
| **Tipo de Arquitetura**       | Container próprio gerenciado na máquina virtual                 | Serviço nativo totalmente gerenciado pela AWS             |
| **Gerenciamento**             | Você cuida de SO, patches, alta disponibilidade e escalabilidade | A AWS gerencia escala, segurança e disponibilidade        |
| **Modelo de Cobrança**       | Custo fixo por hora da instância EC2                             | Cobrança por volume de mensagens e conexões ativas       |
| **Segurança e Certificados** | Configuração manual de certificados SSL/TLS no Mosquitto        | Gerenciamento nativo de certificados X.509 por dispositivo |

### 2.2 Escolha da Dupla e Justificativa

**Escolha Recomendada**: **Opção B: PaaS (AWS IoT Core Nativo)**.

#### Justificativa Técnica e Operacional:

1. **Modelo de Responsabilidade Compartilhada da AWS**:
   - No **Mosquitto (IaaS)**, a equipe da fábrica fica responsável por atualizar o SO, aplicar *patches* de segurança do Linux e do Mosquitto, gerenciar backups, configurar balanceadores de carga e garantir alta disponibilidade (HA).
   - No **AWS IoT Core (PaaS)**, a AWS assume toda a responsabilidade de infraestrutura, incluindo disponibilidade multi-AZ (Múltiplas Zonas de Disponibilidade), auto-scaling automático e mitigação de falhas de hardware.
2. **Segurança Industrial Robusta (Nativa)**:
   - O AWS IoT Core exige autenticação mútua via **certificados digitais X.509 (TLS 1.2/1.3)** por padrão para cada sensor/gateway, integrando-se diretamente com o AWS IAM e políticas de autorização de tópicos. No Mosquitto, gerenciar uma Infraestrutura de Chaves Públicas (PKI) manualmente gera alto custo operacional e risco de brechas de segurança.
3. **Custo-Benefício e Manutenção Operacional**:
   - A cobrança do AWS IoT Core é baseada puramente no consumo (milhões de mensagens transmitidas). Em uma fábrica com telemetria moderada, o custo mensal do IoT Core costuma ser irrisório (poucos dólares/mês), eliminando a necessidade de pagar por instâncias EC2 sobressalentes para manter alta disponibilidade do Mosquitto.

---

## Tópico 3: Segurança e Rede (Regiões AWS e Security Groups)

### 3.1 Escolha da Região AWS: `sa-east-1` (São Paulo) vs. `us-east-1` (N. Virgínia)

**Região Escolhida**: **`sa-east-1` (São Paulo / Brasil)**.

#### Análise do Trade-Off:

- **Latência para o Chão de Fábrica**: A proximidade física reduz a latência de rede para **< 15 a 20 ms** em `sa-east-1`, comparado a **~120 a 150 ms** para `us-east-1`. Em ambientes industriais com atuação em malha fechada e alarmes críticos, a menor latência garante rápida resposta operacional.
- **Conformidade com a LGPD e Soberania de Dados**: A hospedagem em território nacional garante conformidade direta com a Lei Geral de Proteção de Dados (LGPD) e atende requisitos regulatórios e contábeis de auditoria industrial de manter dados operacionais no Brasil.
- **Análise de Custo**: Embora a infraestrutura na região `sa-east-1` seja cerca de 30% a 40% mais cara que em `us-east-1` (devido a impostos e custos locais), o ganho em **estabilidade de latência** e **conformidade regulatória** justifica o investimento para a solução fabril.

---

### 3.2 Configuração de Firewall (Security Group de Entrada / Inbound Rules)

|     Porta     | Protocolo | Serviço / Finalidade                 | Origem Recomendada (Source)                        | Justificativa de Segurança                                                                                 |
| :------------: | :-------: | :------------------------------------ | :------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
|  **22**  |    TCP    | SSH (Acesso ao terminal Linux da EC2) | `IP_VPN_FABRICA` (ex: `200.100.50.10/32`)      | Bloqueia ataques de força bruta ao terminal. Jamais expor para`0.0.0.0/0`.                               |
|  **80**  |    TCP    | HTTP (Proxy Nginx / Redirecionamento) | `0.0.0.0/0` ou `Rede Local da Fábrica`        | Utilizado apenas para redirecionar conexões inseguras para o HTTPS (Porta 443).                            |
| **1880** |    TCP    | Interface do Editor Node-RED          | `IP_ADMIN / VPN` (ex: `10.0.1.50/32`)          | Restringe o acesso ao editor visual de fluxos apenas aos engenheiros e administradores autorizados.         |
| **1883** |    TCP    | MQTT Padrão (Sem criptografia)       | `Rede Interna dos CLPs` (ex: `192.168.1.0/24`) | Permitido estritamente na rede privada local via VPN/Direct Connect para legacy devices sem suporte a TLS.  |
| **8883** |    TCP    | MQTT com Criptografia TLS             | `IPs dos Gateways IoT / Dispositivos Remotos`    | Garante a transmissão segura e criptografada de dados de telemetria trafegados pela Internet.              |
| **443** |    TCP    | HTTPS / AWS IoT Core (WebSockets)     | `0.0.0.0/0` (Com autenticação de usuário)     | Permite conexões seguras e criptografadas para visualização do Dashboard pelos operadores e apps mobile. |

---

## Tópico 4: Diagrama de Blocos da Solução

### 4.1 Visão da Arquitetura em Diagrama Mermaid

```mermaid
flowchart TB
    subgraph ON_PREM [" 🏭 AMBIENTE LOCAL / ON-PREMISES (FÁBRICA) "]
        direction TB
        SENSORS["🌡️ Sensores de Temperatura / Atuadores"] -->|Modbus / RS485| CLP["📟 CLPs Industriais / Edge Gateway"]
        CLP -->|MQTT sobre TLS\nPorta 8883| EDGE_CONN["🔌 Conexão de Borda"]
        OPERATOR["📱 Operadores / Supervisão\n(App Mobile / Dashboard Web)"]
    end

    subgraph AWS [" ☁️ NUVEM AWS (Região: sa-east-1 / São Paulo) "]
        direction TB
    
        subgraph SG [" 🛡️ AWS Security Group (Firewall) "]
            direction TB
            PORT_8883["Porta 8883 (MQTTS)"]
            PORT_443["Porta 443 (HTTPS / WebSockets)"]
            PORT_22["Porta 22 (SSH - Restrito VPN)"]
            PORT_1880["Porta 1880 (Editor Node-RED - Restrito Admin)"]
        end

        subgraph PAAS [" 📡 Serviço PaaS / Broker MQTT "]
            IOT_CORE["AWS IoT Core\n(Gerenciamento Nativo X.509 + MQTT Broker)"]
        end

        subgraph EC2_HOST [" 🖥️ Instância EC2 (t3.small - Ubuntu 24.04 LTS) "]
            NODE_RED["🐳 Container Node-RED\n(Runtime & Dashboards)"]
            EBS_VOL[("💾 AWS EBS Volume (gp3)\nMontado em /var/lib/node-red-data\n(Mapeado para /data do Container)")]
            NODE_RED <-->|Persistência de Fluxos| EBS_VOL
        end

        IOT_CORE -->|Regras de Ingestão / PubSub Interno| NODE_RED
    end

    EDGE_CONN -->|Protocolo: MQTTS | Porta: 8883| PORT_8883
    PORT_8883 --> IOT_CORE
    NODE_RED -->|Protocolo: HTTPS / WebSockets | Porta: 443| PORT_443
    PORT_443 <-->|Visualização dos Dados| OPERATOR
```

---

### 4.2 Esquema Visual em Blocos (ASCII Art)

```text
+-----------------------------------------------------------------------------------+
|                        AMBIENTE LOCAL (ON-PREMISES / FÁBRICA)                      |
|                                                                                   |
|  [ Sensores de Temperatura ] ---> (Modbus) ---> [ CLPs Industriais / Edge Gateway]|
|                                                              |                    |
|                                                              | MQTTS (Porta 8883) |
|                                                              v                    |
+--------------------------------------------------------------|--------------------+
                                                               |
                                                               v
+-----------------------------------------------------------------------------------+
|                     NUVEM AWS (Região sa-east-1: São Paulo / Brasil)               |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  |                  FIREWALL / SECURITY GROUP (PORTAS LIBERADAS)               |  |
|  |  - Porta 8883 (MQTTS) | Porta 443 (HTTPS/WS) | Porta 22 (SSH) | 1880 (Admin)  |  |
|  +-----------------------------------------------------------------------------+  |
|                                       |                                           |
|                                       v                                           |
|  [ BROKER MQTT PAAS ] -------------> [ AWS IoT Core (Autenticação Certificado X.509) ]
|                                       |                                           |
|                                       | Regras de Ingestão / Tópicos              |
|                                       v                                           |
|  [ NODE-RED CONTAINER ] ------------> [ EC2 t3.small (Ubuntu 24.04 + Docker Engine)]
|                                       |                                           |
|                                       | Mapeamento: /data <---> /var/lib/node-red |
|                                       v                                           |
|  [ ARMAZENAMENTO PERSISTENTE ] ----> [ AWS EBS Volume (gp3) ]                    |
|                                       |                                           |
|                                       | HTTPS / WebSockets (Porta 443)            |
|                                       v                                           |
+---------------------------------------|-------------------------------------------+
                                        |
                                        v
+-----------------------------------------------------------------------------------+
|                         OPERADORES / SUPERVISÃO INDUSTRIAL                         |
|                                                                                   |
|           [ App Mobile / Dashboard Web em Tempo Real ] <--- (Porta 443)           |
+-----------------------------------------------------------------------------------+
```

---

### 4.3 Resumo dos Requisitos Obrigatórios do Diagrama

1. **Separação de Ambientes**: Definida claramente entre a fábrica (*On-Premises*) e a nuvem AWS (*sa-east-1*).
2. **Serviços Utilizados**:
   - **AWS IoT Core** (Broker MQTT gerenciado em PaaS).
   - **AWS EC2 `t3.small`** (Instância IaaS executando Docker Engine em Ubuntu 24.04 LTS).
   - **AWS EBS Volume `gp3`** (Armazenamento de bloco persistente para o Docker Volume).
3. **Protocolos e Portas**:
   - `MQTTS` / `TLS 1.2` (Porta `8883`) para comunicação de borda com a nuvem.
   - `HTTPS` / `WebSockets` (Porta `443`) para visualização de dashboards.
   - `SSH` (Porta `22`) e `Node-RED Editor` (Porta `1880`) restritos por VPN/IP estático.
4. **Região AWS**: Provisionada em **`sa-east-1` (São Paulo)** para garantir baixa latência e conformidade legal com a LGPD.
