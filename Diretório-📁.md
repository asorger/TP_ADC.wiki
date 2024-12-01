# 📁 Estrutura do Projeto

Aqui está a estrutura de diretórios e arquivos do projeto:

```plaintext
biblioteca-cli/
│
├── data/                 # Dados persistidos (ex.: JSON, SQLite, etc.)
│   ├── livros.json
│   ├── leitores.json
│   ├── reservas.json
│   └── funcionarios.json
│
├── src/                  # Código-fonte principal
│   ├── livros.py         # Módulo para gerenciar livros
│   ├── leitores.py       # Módulo para gerenciar leitores
│   ├── reservas.py       # Módulo para gerenciar reservas
│   ├── funcionarios.py   # Módulo para gerenciar funcionários
│   └── utils.py          # Funções auxiliares
│
├── tests/                # Testes unitários
│   ├── test_livros.py
│   ├── test_leitores.py
│   └── ...
│
├── main.py               # Entrada principal do programa
├── requirements.txt      # Dependências do projeto
└── README.md             # Documentação inicial do repositório