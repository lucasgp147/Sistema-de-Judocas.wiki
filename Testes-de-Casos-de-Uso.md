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

# Teste: Buscar Aluno
Descrição
Este caso de uso testa a funcionalidade de busca de alunos já cadastrados no sistema.

## Cenário do teste(Buscar Aluno):


ID do   Cenário | Descrição | Passos | Resultado Esperado
-- | -- | -- | --
C1 | Fluxo Principal: Aluno encontrado | Buscar por um aluno existente no   sistema, fornecendo dados corretos (ex.: nome ou número de filiado). | Dados do aluno exibidos   corretamente.
C2 | Fluxo Alternativo: Aluno não   encontrado | Buscar por um aluno inexistente no   sistema, fornecendo dados corretos (ex.: nome ou número de filiado). | Mensagem de "Aluno não   encontrado" exibida.
C3 | Fluxo Alternativo: Dados   insuficientes para busca | Tentar buscar um aluno sem   fornecer informações suficientes (ex.: deixar campos de busca vazios). | Mensagem de "Informações   insuficientes para busca".



## Tabela de decisão(Buscar Aluno):


Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo exibir   aluno?)
-- | -- | -- | -- | --
Aluno   existe no sistema | Sim | Dados exibidos | - | Sim
Aluno não   existe no sistema | Não | Busca falha | "Aluno não encontrado" | Não
Dados   insuficientes fornecidos | Não | Busca falha | "Informações insuficientes   para busca" | Não



## Resultados dos Testes: PENDETE
