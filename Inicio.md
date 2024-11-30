# 📚 Biblioteca CLI - Documentação

Bem-vindo ao repositório da **Biblioteca CLI**, um sistema simples e funcional para gerenciar funcionários, livros, reservas e leitores diretamente do terminal utilizando Python.

---

## ✨ Funcionalidades

- **Criar, ler e gerenciar funcionários**:
  - Cadastrar novos funcionários.
  - Listar e visualizar detalhes de funcionários existentes.
  - Atualizar ou excluir registros de funcionários.

- **Gerenciamento de livros**:
  - Adicionar novos livros ao sistema.
  - Listar e buscar livros disponíveis.
  - Atualizar informações ou remover livros.

- **Reservas**:
  - Criar novas reservas para livros.
  - Verificar reservas ativas e gerenciar seu status.
  - Cancelar ou concluir reservas.

- **Leitores**:
  - Registrar novos leitores.
  - Listar leitores cadastrados e seus dados.
  - Associar leitores a reservas.

---

## 🚀 Como Usar

1. **Iniciar o programa**:
   Ao executar o programa, você verá um menu interativo no terminal com opções para gerenciar funcionários, livros, leitores e reservas.

2. **Exemplo de uso**:
   - **Adicionar um livro**:
     1. Escolha a opção `1 - Gerenciar Livros`.
     2. Em seguida, escolha `1 - Adicionar Livro`.
     3. Preencha as informações do livro conforme solicitado.

   - **Criar uma reserva**:
     1. Escolha a opção `3 - Gerenciar Reservas`.
     2. Escolha `1 - Criar Reserva`.
     3. Selecione o leitor e o livro desejados.

   - **Visualizar leitores cadastrados**:
     1. Escolha `4 - Gerenciar Leitores`.
     2. Escolha `2 - Listar Leitores`.

---

## 📁 Estrutura do Projeto

```plaintext
biblioteca-cli/
│
├── save/                 # Dados persistidos (ex.: JSON)
│   ├── livros.json
│   ├── leitores.json
│   ├── emprestimos.json
│   └── funcionarios.json
│
├── src/                  # Código-fonte principal
│   ├── livros.py         # Módulo para gerenciar livros
│   ├── leitores.py       # Módulo para gerenciar leitores
│   ├── io_ficheiros.py   # Módulo para gerenciar os ficheiros
│   ├── emprestimos.py    # Módulo para gerenciar reservas
│   ├── funcionarios.py   # Módulo para gerenciar funcionários
│   └── main.py           # Funções auxiliares
│
│
├── requirements.txt      # Dependências do projeto
└── README.md             # Documentação inicial do repositório