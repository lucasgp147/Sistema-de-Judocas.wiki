# Teste: Adicionar Aluno
Descrição
Este caso de uso testa o registro de um aluno no sistema, incluindo fluxos principais e alternativos.

## Cenário do teste(Adicionar Aluno):


ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Observações
-- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Cadastro   bem-sucedido de um aluno | Seguir o fluxo do caso de uso:   Adicionar Aluno | Aluno cadastrado com sucesso;   número de filiado gerado | [Sim/Não] | -
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos e tentar   concluir o cadastro | Mensagem de erro sobre os campos   inválidos; cadastro não concluído | [Sim/Não] | -
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Não preencher campos obrigatórios   e tentar cadastrar | Mensagem de erro solicitando o   preenchimento dos campos obrigatórios | [Sim/Não] | -

## Tabela de decisão(Adicionar Aluno):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada(Devo cadastra   aluno?)
-- | -- | -- | -- | --
Todos os   dados são válidos | Sim | Cadastro realizado | - | Sim
Dados   obrigatórios ausentes | Não | Cadastro falha | "Preencher campos   obrigatórios" | Não
Dados   inválidos fornecidos | Não | Cadastro falha | "Dados inválidos   fornecidos" | Não



## Resultados dos Testes: PENDETE