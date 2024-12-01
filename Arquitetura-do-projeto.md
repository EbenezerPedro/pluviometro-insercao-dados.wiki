## Arquitetura Geral
### 1. Camada de Frontend

  **Descrição:** A interface do usuário é construída usando HTML, CSS e JavaScript.

 **Principais componentes:**
* Formulário para inserção de dados: Campos para data, hora, volume coletado, cidade, bairro e observações.
* Tabela dinâmica ou gráficos para exibir dados inseridos.
* Scripts de validação no cliente para garantir que os dados básicos sejam válidos antes de enviar ao servidor.

### 2. Camada de Backend

**Descrição:** Responsável por gerenciar a lógica de negócio e a interação com o banco de dados.

**Ferramentas sugeridas:**
* Node.js (JavaScript no servidor).
* Express.js para criar APIs.

**Principais responsabilidades:**
* Receber e validar dados enviados pelo frontend.
* Inserir, consultar, atualizar e excluir registros no MongoDB.
* Implementar autenticação básica (usuários com login/senha).

### 3. Banco de Dados

**MongoDB Compass:**

Ferramenta de interface gráfica para gerenciar e visualizar dados armazenados no MongoDB.

![Captura de tela 2024-11-26 201550](https://github.com/user-attachments/assets/1e78ff8b-3005-40b4-bced-82b1f5550f21)

### Benefícios dessa Arquitetura

* **Simples e direta:**  Ferramentas básicas e configuráveis.
* **Colaborativa:**  Permite que múltiplos usuários insiram e visualizem dados.
* **Escalável:**  MongoDB suporta fácil expansão e consultas complexas.
* **Acessível:**  HTML, CSS e JavaScript são tecnologias amplamente conhecidas e compatíveis com navegadores.

Link da figma do projeto [Pluviometro](https://www.figma.com/design/0xbMHH0InTiDjTUKUT0e32/PLUVIOMETRO)

 
[1.PROPOSTA](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/1.Proposta)

[CONCEITO DE UM PLUVIÔMETRO](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Conceito-de-um-pluvi%C3%B4metro)

[REQUISITOS DE SISTEMA](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Requisitos-de-sistema)

[FERRAMENTAS UTILIZADO NA CRIAÇÃO DE SISTEMA](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Ferramentas-utilizado-na-cria%C3%A7%C3%A3o-de-sistema)

[INSTRUÇÕES DE EXECUÇÃO](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Instru%C3%A7%C3%B5es-de-Execu%C3%A7%C3%A3o)
