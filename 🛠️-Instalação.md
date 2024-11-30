Para instalar e rodar a **Biblioteca Teca-teca**, siga os passos abaixo:

## 1. Clone o Repositório

Primeiramente, clone o repositório para sua máquina local. Isso pode ser feito com o comando `git clone`. Se você não tem o Git instalado, pode baixar [aqui](https://git-scm.com/downloads).

Abra o terminal e execute o comando:

git clone https://github.com/asorger/TP_ADC.git

2\. Instale as Dependências
---------------------------

O projeto foi desenvolvido em Python, e você precisará instalar as dependências necessárias para rodar o programa.

Antes de continuar, verifique se você tem o Python 3.7 ou superior instalado. Caso não tenha, baixe o Python em [python.org](https://www.python.org/downloads/).

Instale as dependências do projeto usando o **pip**. O arquivo `requirements.txt` lista todas as bibliotecas necessárias.

Execute o seguinte comando no terminal dentro da pasta do projeto:

`pip install -r requirements.txt`

Isso instalará todas as dependências que o projeto precisa para funcionar corretamente.

3\. Execute o Programa
----------------------

Após a instalação das dependências, você está pronto para rodar o programa.

No terminal, execute o seguinte comando para iniciar o sistema:

`python main.py`

Isso iniciará o programa no terminal, e você verá o menu interativo, onde poderá gerenciar livros, leitores, funcionários e empréstimos.