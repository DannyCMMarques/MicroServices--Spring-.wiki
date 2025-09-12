<img width="266" height="398" alt="image" src="https://github.com/user-attachments/assets/0b0ab3cc-c89c-4748-b6dd-6ec542335ea7" />

O Circuit Breaker (disjuntor) é um padrão de projeto usado para proteger sistemas distribuídos contra falhas em cascata. Ele atua como um interruptor que monitora chamadas para serviços externos e, ao detectar muitas falhas consecutivas, interrompe temporariamente essas chamadas para evitar sobrecarga e permitir que o sistema se recupere.
🧩 Como funciona?
O Circuit Breaker opera em três estados principais:
Fechado (Closed): As chamadas são feitas normalmente. Se houver falhas, elas são registradas.
Aberto (Open): Após um número limite de falhas, o circuito "abre" e bloqueia novas chamadas por um tempo determinado.
Meio Aberto (Half-Open): Após o tempo de espera, o circuito permite algumas chamadas de teste. Se forem bem-sucedidas, ele volta ao estado fechado.
🛠 Aplicação no Spring Boot
No ecossistema Spring, o Circuit Breaker é geralmente implementado com a biblioteca Resilience4j, que é leve, modular e compatível com o Spring Boot.
Essa integração permite aplicar o padrão de forma declarativa, ou seja, sem precisar escrever lógica complexa. Você pode definir comportamentos como:
Quando o circuito deve abrir.
Quanto tempo ele deve permanecer aberto.
Qual método deve ser chamado como alternativa (fallback) em caso de falha.
🎯 Benefícios
Resiliência: Protege o sistema contra falhas externas.
Estabilidade: Evita sobrecarga em serviços instáveis.
Recuperação automática: Testa se o serviço voltou ao normal.
Flexibilidade: Permite definir comportamentos personalizados.
Monitoramento: Pode ser integrado com ferramentas de observabilidade como Spring Boot Actuator.
📌 Boas práticas
Use fallback com lógica útil, como retornar dados padrão ou mensagens amigáveis.
Combine com outros padrões como Retry (tentativas automáticas), Rate Limiter (limite de chamadas) e Bulkhead (isolamento de recursos).
Monitore métricas para ajustar configurações conforme o comportamento real do sistema.
Evite circuitos muito sensíveis, que abrem com poucas falhas, ou muito tolerantes, que demoram a abrir.