# Teste: Adicionar Aluno
Descrição
Este caso de uso testa o registro de um aluno no sistema, incluindo fluxos principais e alternativos.

## Cenário do teste Adicionar Aluno:


ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Observações
-- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Cadastro   bem-sucedido de um aluno | Seguir o fluxo do caso de uso:   Adicionar Aluno | Aluno cadastrado com sucesso;   número de filiado gerado | [Sim/Não] | -
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos e tentar   concluir o cadastro | Mensagem de erro sobre os campos   inválidos; cadastro não concluído | [Sim/Não] | -
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Não preencher campos obrigatórios   e tentar cadastrar | Mensagem de erro solicitando o   preenchimento dos campos obrigatórios | [Sim/Não] | -

## Tabela de decisão:

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro
-- | -- | -- | --
Todos os dados são válidos | Sim | Cadastro realizado | -
Dados obrigatórios ausentes | Não | Cadastro falha | "Preencher campos obrigatórios"
Dados inválidos fornecidos | Não | Cadastro falha | "Dados inválidos fornecidos"
- | -| - | -
Ação | Cadastrar aluno| Cadastro deve acontecer? ↑↑↑| -

<p><strong>Ação Realizada</strong>: Teste verificou o cadastro de um aluno no sistema, cobrindo fluxos principais e alternativos.</p><!--EndFragment-->
</body>
</html>

Resultados dos Testes: