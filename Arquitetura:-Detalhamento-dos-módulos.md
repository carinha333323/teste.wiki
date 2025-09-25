Esta seção aprofunda na arquitetura e implementação dos módulos principais do sistema ReciclaAi, detalhando o fluxo de execução, os componentes envolvidos e a aplicação de padrões de projeto para funcionalidades chave.

## Módulo de Gestão de Usuários e Autenticação
Móddulo responsável por todo o ciclo de vida do usuário, desde seu registro e autenticação até a gestão de seu perfil e permissões. Garante a segurança e a identidade dos atores no sistema.

**Principais Funcionalidades:**

- Cadastro de usuário com diferentes perfis (Produtor, Coletor, cooperativa).
- Autenticação via API com JWT (Login/Logout).
- Gerenciamento de perfil e endereços.

### Funcionalidade: Cadastro de Usuário
Aplicamos o padrão Factory Method para criar diferentes tipos de usuários de forma desacoplada e extensível.
#### Fluxo de Execução e Padrão de Projeto (Factory Method):

O processo de registro é coordenado pelo Controller (ViewSet do Django), que recebe os dados enviados pelo formulário no React. Para evitar uma lógica condicional extensa e de difícil manutenção no Controller, a criação da instância correta do usuário é delegada à UsuarioFactory.
Essa fábrica atua como um especialista: a partir do tipo de perfil informado (“PRODUTOR” ou “COLETOR”) e dos dados do novo usuário, ela seleciona internamente a classe de modelo apropriada e invoca o método de construção específico. Esse método pode incluir lógicas próprias, como a definição de permissões iniciais ou a criação de perfis relacionados.
Essa abordagem desacopla o Controller da lógica de instanciação, resultando em um sistema mais organizado, limpo e fácil de manter. Além disso, facilita a expansão futura com novos tipos de perfil sem a necessidade de alterar o código do Controller.
#### Diagrama
<img width="1920" height="1080" alt="Funcionalidade - Cadastro de usuariios" src="https://github.com/user-attachments/assets/aa5ce208-faa7-4381-a59c-ea858d4fa8cb" />

## Módulo de Coletas e logística

Gerencia todo o processo de coleta, desde o agendamento inicial até a confirmação final, conectando produtores e coletores.

*Principais Funcionalidades:*

Agendamento de Coleta com data e hora.
Busca de Receptores de Recicláveis.
Solicitação de confirmação de coleta.
Notificação de coleta próxima.

![Untitled diagram _ Mermaid Chart-2025-09-25-092027](https://github.com/user-attachments/assets/4d62abd1-ac7f-4840-be0f-f383def89548)



