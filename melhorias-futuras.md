### **Estrutura de Pastas e Arquivos para Clean Architecture**

### 1. **lib/**

- **core/**: Contém configurações globais e utilitários.
    - **config/**: Configurações globais do aplicativo.
        - firebase_options.dart: Configurações do Firebase.
    - **utils/**: Utilitários e helpers.
        - `hour_helpers.dart`: Funções auxiliares relacionadas a horas.
- **data/**: Contém a implementação dos repositórios e fontes de dados.
    - **models/**: Modelos de dados.
        - `costs.dart`: Modelo de dados para despesas.
        - `expenses.dart`: Modelo de dados para receitas.
        - user_model.dart: Modelo de dados para usuários.
    - **repositories/**: Implementação dos repositórios.
        - `costs_repository.dart`: Repositório para despesas.
        - `expenses_repository.dart`: Repositório para receitas.
        - `user_repository.dart`: Repositório para usuários.
    - **datasources/**: Fontes de dados (API, Firebase, etc).
        - `firebase_datasource.dart`: Fonte de dados do Firebase.
- **domain/**: Contém as entidades, casos de uso e interfaces dos repositórios.
    - **entities/**: Entidades do domínio.
        - `costs_entity.dart`: Entidade de despesas.
        - `expenses_entity.dart`: Entidade de receitas.
        - `user_entity.dart`: Entidade de usuários.
    - **repositories/**: Interfaces dos repositórios.
        - `costs_repository.dart`: Interface do repositório de despesas.
        - `expenses_repository.dart`: Interface do repositório de receitas.
        - `user_repository.dart`: Interface do repositório de usuários.
    - **usecases/**: Casos de uso.
        - `get_costs.dart`: Caso de uso para obter despesas.
        - `get_expenses.dart`: Caso de uso para obter receitas.
        - `get_user.dart`: Caso de uso para obter usuário.
        - `save_cost.dart`: Caso de uso para salvar despesas.
        - `save_expense.dart`: Caso de uso para salvar receitas.
- **presentation/**: Contém a camada de apresentação (UI).
    - **components/**: Componentes reutilizáveis.
        - menu.dart: Menu lateral.
    - **screens/**: Telas do aplicativo.
        - `costs_screen.dart`: Tela de despesas.
        - `dashboard_screen.dart`: Tela do dashboard.
        - `expenses_screen.dart`: Tela de receitas.
        - home_screen.dart: Tela inicial.
        - login_screen.dart: Tela de login.
        - register_screen.dart: Tela de registro.
        - report_screen.dart: Tela de relatórios.
        - `reset_password_modal.dart`: Modal de redefinição de senha.
        - `verifyemail_screen.dart`: Tela de verificação de email.
    - **widgets/**: Widgets reutilizáveis.
        - `terms_of_service_dialog.dart`: Diálogo de termos de serviço.
- **services/**: Contém serviços que interagem com APIs externas ou Firebase.
    - auth_service.dart: Serviço de autenticação.

### **Explicação**

1. **core/**: Contém configurações globais e utilitários que podem ser usados em todo o aplicativo.
2. **data/**: Implementação dos repositórios e fontes de dados. Aqui é onde a lógica de acesso aos dados é implementada.
3. **domain/**: Contém as entidades, casos de uso e interfaces dos repositórios. Esta camada é independente de qualquer framework ou tecnologia específica.
4. **presentation/**: Contém a camada de apresentação, incluindo componentes, telas e widgets. Esta camada é responsável pela interface do usuário.
5. **services/**: Serviços que interagem com APIs externas ou Firebase.

### **Passos para Adaptação**

1. **Mover Arquivos**: Mover os arquivos existentes para as novas pastas conforme a estrutura acima.
2. **Atualizar Imports**: Atualizar os imports nos arquivos para refletir a nova estrutura de pastas.
3. **Manter Funcionalidade**: Garantir que todas as funcionalidades do aplicativo permaneçam intactas após a reorganização.

### **Benefícios**

- **Manutenção**: Facilita a manutenção e escalabilidade do projeto.
- **Separação de Responsabilidades**: Cada camada tem uma responsabilidade clara e bem definida.
- **Testabilidade**: Facilita a escrita de testes unitários e de integração.































































