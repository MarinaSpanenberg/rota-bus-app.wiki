# Testes e Qualidade

* **Testes Unitários**

Os testes unitários do RotaBus foram implementados para garantir que cada função e componente do sistema funcione corretamente de forma isolada. Esses testes cobrem funções críticas como autenticação, busca de rotas, cadastro de usuários, e gerenciamento de dados de empresas e ônibus. Os testes unitários foram feitos manuais. 

**Os testes unitários cobrem:**
1.utenticação: Verificação de login e logout de usuários.
2. Cadastro: Testes para criar novos usuários e empresas, garantindo que todos os campos obrigatórios sejam preenchidos corretamente.
3. Busca de Rotas: Verificação de que a pesquisa de rotas retorna os resultados esperados.
4. Gerenciamento de Dados: Testes para adicionar, editar e remover informações de ônibus e rotas.

* **Testes de Integração**

Os testes de integração verificam se os diferentes componentes do sistema funcionam juntos corretamente. Esses testes garantem que o frontend do RotaBus se comunique de maneira adequada com a API backend. Utilizamos a ferramenta Postman manualmente para simular requisições HTTP e verificar as respostas da API. 

**Os testes de integração cobrem:**
1. Os fluxos de trabalho completos, como cadastro de usuários, busca de rotas, e notificação de problemas.


* **Cobertura de Testes**

Efetuamos a cobertura de testes E2E manualmente, ou seja, foram efetuados no front-end do aplicativo, verificando o funcionamento das funcionalidade, do layout, do login, do cadastro, dos botões, das mensagens de sucesso, do acompanhando no mapa em tempo real... 

1. Teste 01 - Validação do layout
2. Teste 02 - Validação do cadastro de usuário para passageiro e empresa
3. Teste 03 - Validação do longin para passageiro e empresa
4. Teste 04 - Validação do esqueci minha senha 
5. Teste 05 - Validação da tela inicial - mapa 
6. Teste 06 - Validação da barra de pesquisa 
7. Teste 07 - Validação dos detalhes da rota ao clicar em uma rota 
8. Teste 08 - Validação da localização do ônibus ao clicar no detalhes da rota
9. Teste 09 - Validação do painel de usuário 
10. Teste 10 - Validação do editar perfil 
11. Teste 11 - Validação de pontos favoritos 
12. Teste 12 - Validação do botão de deletar conta
13. Teste 13 - Validação do botão sair da conta
14. Teste 14 - Validação do cadastro de ônibus pela empresa
15. Teste 15 - Validação do buscar pela placa de ônibus pela empresa 

Estes foram alguns testes funcionais E2E que foram efetuados no aplicativo de transporte urbano RotaBus. 


