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

* **Monitoramento:**

**Ferramentas de Monitoramento:**
1. Prometheus: Ferramenta de monitoramento e alerta open-source que coleta e armazena métricas como CPU, memória, tempo de resposta e taxas de erro.
2. Grafana: Ferramenta de visualização que pode ser integrada ao Prometheus para criar dashboards interativos.

**Práticas de Monitoramento:**
1. Configure Prometheus para coletar métricas do sistema RotaBus.
2. Crie dashboards no Grafana para visualizar essas métricas em tempo real.
3. Defina alertas no Prometheus para notificar administradores em caso de problemas (ex.: aumento na taxa de erros, alta utilização de CPU).

**Exemplo de Configuração de Prometheus:**
1. Instale Prometheus no servidor.
2. Adicione um job no arquivo de configuração prometheus.yml para monitorar o RotaBus: scrape_configs:
  - job_name: 'rotabus'
    static_configs:
      - targets: ['localhost:9090']
3. Inicie o Prometheus e acesse a interface web para verificar a coleta de métricas.

**Procedimentos de Backup:**
1. Realize backups regulares do banco de dados e dos arquivos de configuração.
2. Utilize ferramentas como pg_dump para bancos de dados PostgreSQL: pg_dump -U username -h hostname -Fc dbname > backupfile.dump
3. Armazene os backups em um local seguro, preferencialmente em um serviço de armazenamento em nuvem.

