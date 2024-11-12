# Manutenção e Suporte 

**Logs de Erros**

* Onde Encontrar Logs de Erros:

1. Os logs de erros são armazenados no servidor onde o RotaBus está hospedado.
2. Para acessar os logs de erro, você pode usar a linha de comando e executar: tail -f /var/log/rotabus/app.log (esse comando exibirá em tempo real as novas entradas adicionadas ao arquivo de log).

* Como Interpretar os Logs:

1. Os logs geralmente contêm informações detalhadas sobre erros, incluindo a data e hora, nível de severidade (INFO, WARNING, ERROR), e a mensagem de erro.
2. Um exemplo de uma entrada de log pode ser: 2024-11-11 14:23:45,123 ERROR [RouteService] - Falha ao buscar rota: ID não encontrado
Data e Hora: 2024-11-11 14:23:45,123
Nível de Severidade: ERROR
Componente: RouteService
Mensagem: Falha ao buscar rota: ID não encontrado




