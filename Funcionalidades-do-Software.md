O RotaBus oferece um conjunto robusto de funcionalidades que visam simplificar o transporte público para passageiros e empresas. Com cadastro fácil, login seguro, busca eficiente de rotas, e visualização em tempo real, o RotaBus proporciona uma experiência de uso intuitiva e prática. As empresas podem gerenciar suas frotas e comunicar problemas rapidamente, enquanto os passageiros beneficiam-se de informações precisas e atualizadas sobre suas rotas favoritas.

**Funcionalidades do Software:**

* **Cadastro de Passageiros e Empresas:**
A funcionalidade de cadastro de passageiros permite a criação de contas mediante o fornecimento de informações básicas, como nome de usuário, endereço de e-mail e senha. Entretanto, o cadastro das empresas só permite a criação de contas mediante ao fornecimento do cnpj, endereço de e-mail e senha. 
**Casos de uso:** 
Passageiro/Empresa preenche formulário de cadastro; 
sistema valida informações e cria um perfil de usuário; 

* **Login com Usuário e Senha:**
A funcionalidade de login permite que usuários autenticados acessem suas contas. **Casos de Uso:** Usuário insere e-mail e senha; 
sistema verifica credenciais e permite acesso.

* **Buscar rotas:**
A funcionalidade de busca de rotas opera através de uma barra de pesquisa intuitiva. **Casos de Uso:** Usuário insere termos de pesquisa (ex.: bairro, número da linha); sistema retorna uma lista de rotas correspondentes.

* **Visualização de Detalhes das Paradas:**
A funcionalidade de visualização de detalhes das paradas exibe informações essenciais para o usuário. **Casos de Uso:** Usuário seleciona uma parada; sistema exibe detalhes como localização, horários de chegada e partida.

* **Escolha de Ônibus e Visualização de Mapa em Tempo Real:**
Permite que usuários escolham um ônibus e acompanhem seu percurso em um mapa. **Casos de Uso:** Usuário seleciona uma rota e um ônibus específico; sistema mostra a localização atual do ônibus em um mapa em tempo real.

* **Cadastro de Ônibus e Rotas pelas Empresas:**
Permite que as empresas possam cadastrar seus ônibus e as respectivas rotas no sistema. **Casos de Uso:** Empresa preenche informações sobre o ônibus e a rota; sistema valida e adiciona as informações ao banco de dados.

* **Visualização em Tempo Real pelos Empresas:** 
Permite que as empresas possam acompanhar a localização de seus ônibus em tempo real e localizar possíveis problemas ao longo do trajeto. **Casos de Uso:** Empresa acessa a tela inicial com os ônibus no mapa em andamento; sistema exibe a localização dos ônibus em tempo real.

* **Notificação de Problemas aos Passageiros:**
Permite que as empresas podem notificar passageiros sobre problemas na operação dos ônibus. **Casos de Uso:** Empresa envia uma notificação através do sistema; sistema entrega a notificação aos passageiros afetados.

**Requisitos Funcionais:**

1. O sistema deve permitir que os usuários façam login com e-mail e senha, como passageiro e empresa. 
2. O sistema deve enviar notificações para o e-mail cadastrado pelo usuário, caso ele clique no botão “Esqueci minha senha”.
3. O sistema deve incluir uma barra de pesquisa, permitindo que o usuário pesquise por rotas/bairros.
4. O sistema deve permitir que o usuário edite suas informações.
5. O sistema deve permitir que o usuário delete sua conta no app.
6. O sistema deve permitir que as empresas cadastrem seus ônibus e informações relacionadas a eles.
7. O sistema deve permitir que selecione o ônibus 
8. O sistema deve permitir selecionar as paradas 
9. O sistema deve permitir o passageiro ver as notícias enviadas pelas empresas no app 
10. O sistema deve permitir que as empresas editem as informações relacionadas a seus ônibus.
11. O sistema deve permitir que as empresas cancelem seu cadastro no app.

**Requisitos não funcionais:**

1. O sistema deve responder a todas as requisições em até 2 segundos.
2. O sistema deve enviar uma notificação para o usuário quando o ônibus estiver perto.
3. O sistema deve permitir que o usuário favorite seus ônibus/paradas mais utilizadas e separe eles em um menu específico.
4. O sistema deve permitir que o ônibus seja rastreado em tempo real.
5. O sistema deve ter uma interface acessível.
6. O sistema deve ter um design bonito e marcante.
7. O sistema deve ser responsivo.
8. O sistema deve indicar através de notificações quando o ônibus realizar algum desvio.
9. O sistema deve indicar se o ônibus possui elevador para cadeirantes.

**Diagrama de Caso de Uso:**

graph TD
    A[Passageiro] -->|Realizar| B(Login com E-mail e Senha)
    A -->|Cadastrar| C(Cadastro de Passageiros e Empresas)
    A -->|Pesquisar| D(Busca de Rotas)
    A -->|Visualizar| E(Detalhes das Paradas)
    A -->|Escolher| F(Ônibus e Visualização de Mapa)
    A -->|Editar| G(Editar Informações)
    A -->|Deletar| H(Deletar Conta)
    A -->|Favoritar| I(Favoritar Ônibus/Paradas)

    J[Empresa] -->|Cadastrar| K(Cadastro de Ônibus e Rotas)
    J -->|Visualizar| L(Visualização em Tempo Real)
    J -->|Editar| M(Editar Informações de Ônibus)
    J -->|Cancelar| N(Cancelar Cadastro)
    J -->|Notificar| O(Notificação de Problemas)

    subgraph Funcionalidades do Sistema
    B
    C
    D
    E
    F
    G
    H
    I
    K
    L
    M
    N
    O
    end

