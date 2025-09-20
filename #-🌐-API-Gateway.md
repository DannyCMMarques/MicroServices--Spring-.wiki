
## 📌 Definição
O **API Gateway** é um **ponto único de entrada** para clientes (web, mobile, IoT) em uma arquitetura de microsserviços.  
Ele funciona como um **roteador inteligente** que recebe chamadas de API, aplica regras de segurança e políticas organizacionais, e encaminha para os serviços de back-end corretos, retornando a resposta ao cliente em um pacote único.

---

## 🎯 Principais responsabilidades
- 🔒 **Segurança** → autenticação, autorização (OAuth, API Keys), rate limiting, firewall de APIs.  
- 🚏 **Roteamento** → decide para qual serviço ou BFF enviar a requisição.  
- ⚡ **Performance** → cache de respostas, compressão e redução de latência.  
- 🧩 **Agregação (Composição de API)** → junta dados de múltiplos microsserviços e retorna uma resposta consolidada.  
- 🔄 **Tradução de protocolo e dados** → converte formatos (ex.: JSON ↔ XML) e protocolos (HTTP ↔ gRPC).  
- 📊 **Monitoramento & Observabilidade** → coleta logs, métricas e dados analíticos.  
- 🛡️ **Proteção contra ameaças** → DDoS, uso malicioso de APIs, políticas de segurança centralizadas.  

---

## ⚖️ Balanceamento de carga
O API Gateway ajuda a distribuir chamadas entre múltiplas instâncias de um mesmo serviço:  
1. 🔍 Descobre as instâncias (via **Eureka**, **Consul** ou configuração estática).  
2. 🔄 Aplica estratégias como:  
   - **Round Robin** → distribui alternadamente.  
   - **Random** → escolha aleatória.  
   - **Weighted** → mais tráfego para instâncias com mais recursos.  
   - **Least Connections** → envia para a menos ocupada.  
3. 🚑 Se uma instância cair, o Gateway redireciona para outra saudável.  

---

## 🚀 Recursos adicionais
- 🗃️ **Cache** → guarda localmente respostas frequentes para melhorar o tempo de resposta e reduzir carga no servidor.  
- 📦 **Compactação** → comprime respostas grandes, economizando banda.  
- ⏱️ **Rate Limiting** → define quantas vezes um cliente pode chamar uma API em um intervalo de tempo, evitando sobrecarga.  
- 🔗 **Orquestração de fluxo de trabalho** → divide uma requisição em várias chamadas internas, agrupa os resultados e devolve ao cliente em uma única resposta.  
- 🌍 **Multiambiente** → pode rodar na nuvem, local (on-premises) ou em ambientes híbridos.  
- 🔄 **Versionamento de APIs** → garante que diferentes versões possam coexistir sem impactar clientes.  

---

## 🆚 API Gateway x Service Discovery
- 🔎 **Service Discovery (Eureka, Consul, Zookeeper)** → catálogo dinâmico com instâncias ativas.  
- 🌐 **API Gateway** → usa esse catálogo para rotear, balancear e aplicar políticas de segurança, cache e monitoramento.  

---

## 🛠️ Exemplo prático
Uma aplicação de restaurante:  
- O usuário acessa **menu**, **avaliações**, **pagamento** e **mapa** pelo app.  
- Cada recurso vem de um microsserviço diferente.  
- O **API Gateway** recebe a requisição, busca dados de todos os microsserviços, agrega e devolve em **uma única resposta**.  

---

## ✅ Resumo final
O **API Gateway** é a **porta de entrada centralizada** dos microsserviços.  
Ele cuida de:
- 🔒 Segurança  
- 🚏 Roteamento inteligente  
- ⚖️ Balanceamento de carga  
- 🗃️ Cache  
- 🧩 Agregação de dados  
- 📊 Monitoramento  

Com isso, garante que o sistema seja **seguro, escalável, eficiente e fácil de consumir**.
