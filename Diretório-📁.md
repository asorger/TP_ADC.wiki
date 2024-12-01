# 📁 Estrutura do Projeto

Aqui está a estrutura de diretórios e arquivos do projeto:

```plaintext
biblioteca-cli/
│
├── docs/                 # Documentos criados pelo sphinx
│
├── src/                  # Código-fonte principal
│   │
│   ├── save/             # Dados persistidos (ex.: JSON, SQLite, etc.)
│   │   ├── livros.json
│   │   ├── leitores.json
│   │   ├── reservas.json
│   │   └── funcionarios.json
│   │
│   ├── livros.py         # Módulo para gerenciar livros
│   ├── leitores.py       # Módulo para gerenciar leitores
│   ├── reservas.py       # Módulo para gerenciar reservas
│   ├── funcionarios.py   # Módulo para gerenciar funcionários
│   └── io_ficheiros.py   # Módulo para salvar e carregar dados
│   └── main.py           # Módulo para correr o programa
│
├── requirements.txt      # Dependências do projeto
└── README.md             # Documentação inicial do repositório