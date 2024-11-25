Esta página documenta os principais casos de uso do#  Sistema de Judocas.

## 1 Requisitos

1. Descrição Geral
O sistema é uma aplicação para gerenciar competições de judocas, com funcionalidades como cadastro de judocas, registro de lutas e exibição de resultados. Ele também armazena informações financeiras relacionadas às inscrições e prêmios em dinheiro.

1.1 Catálogo dos Atores
|Ator|Descrição|            
|----------------|-------------------------------|
|Secretário|Usuário da máquina de vender bilhetes.
|Professor|Usuário da máquina de vender bilhetes.
|Aluno|Usuário da máquina de vender bilhetes.

![](https://github.com/lucasgp147/Sistema-de-Judocas/blob/master/docs/Diagrama%20de%20Casos%20de%20Uso.PNG)

## Caso de Uso 1: Cadastro de Judocas
- **Ator Principal:** Administrador
- **Fluxo Principal:**
  1. Administrador acessa a página de cadastro.
  2. Insere informações do judoca (nome, idade, peso).
  3. Clica em "Salvar".
  4. Sistema armazena as informações e exibe uma mensagem de sucesso.

## Tabela de Cenários
| Cenário               | Entrada                  | Saída Esperada            |
|-----------------------|--------------------------|---------------------------|
| Cadastro válido       | Nome: Lucas, Idade: 25  | "Cadastro realizado com sucesso." |
| Cadastro inválido     | Nome vazio              | "Erro: Nome obrigatório." |