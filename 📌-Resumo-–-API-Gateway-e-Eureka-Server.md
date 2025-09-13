📌 Resumo – API Gateway e Eureka Server
🔹 Eureka Server

Definição: Serviço de Service Registry (registro de serviços) da Netflix OSS, muito usado no Spring Cloud.

Função principal:

Permitir que microsserviços se registrem automaticamente quando iniciam.

Disponibilizar uma lista de serviços disponíveis para outros microsserviços encontrarem uns aos outros.

Problema que resolve:

Em ambientes distribuídos, instâncias de serviços sobem e descem o tempo todo, mudando IP/porta.

O Eureka atua como um “catálogo dinâmico” de serviços disponíveis.

Características:

Registro automático dos microsserviços.

Descoberta dinâmica de serviços (Service Discovery).

Health checks (sabe se uma instância está ativa).

Tolerante a falhas (mecanismo de auto-preservação).

👉 Resumindo: É a lista telefônica dos microsserviços.

🔹 API Gateway

Definição: Um ponto único de entrada para clientes acessarem microsserviços.

Função principal:

Receber requisições externas (de apps web, mobile, etc.) e direcionar para o microsserviço correto.

Centralizar regras de segurança, autenticação e roteamento.

Problema que resolve:

Sem o Gateway, o cliente teria que saber o endereço de cada microsserviço.

Facilita a manutenção e aumenta a segurança, pois oculta os microsserviços internos.

Características:

Roteamento dinâmico (pode usar o Eureka para descobrir serviços).

Balanceamento de carga (several instances de um mesmo serviço).

Autenticação/Autorização (JWT, OAuth2, etc.).

Rate limiting (limitar número de requisições).

Cache, logging, monitoramento e métricas.

Transformação de requisições e respostas (ex: reescrever headers, JSON → XML).

👉 Resumindo: É o porteiro/guardião que recebe todas as chamadas externas e decide para onde mandar.

🔹 Diferença Essencial

Eureka Server → Mantém quem são e onde estão os microsserviços (descoberta).

API Gateway → Recebe a requisição do cliente externo e a encaminha para o microsserviço correto (entrada centralizada).

🔹 Como funcionam juntos

Microsserviços (PedidoService, PagamentoService, etc.) se registram no Eureka Server.

O API Gateway consulta o Eureka para saber onde está cada serviço.

O cliente chama apenas o API Gateway.

O Gateway escolhe uma instância saudável (via Eureka) e encaminha a requisição.

📊 Analogia simples:

Eureka = Lista telefônica (sabe os números de cada pessoa/serviço).

API Gateway = Recepcionista (recebe a ligação e conecta você com a pessoa certa).