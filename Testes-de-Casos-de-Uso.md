# Teste: Adicionar Aluno
Descrição
Este caso de uso testa o registro de um aluno no sistema, incluindo fluxos principais e alternativos.

## Cenário do teste(Adicionar Aluno):


ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido de acordo com o esperado? | Observações
-- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Cadastro   bem-sucedido de um aluno | Seguir o fluxo do caso de uso:   Adicionar Aluno | Aluno cadastrado com sucesso;   número de filiado gerado | Parcialmente Sim | O número de filiado não foi gerado nem confirmado ao cadastrar o aluno
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos e tentar   concluir o cadastro | Mensagem de erro sobre os campos   inválidos; cadastro não concluído | Não | dados inválidos foram fornecidos e mesmo assim o cadastra foi informado como "Aluno cadastrado com sucesso!". vide print 2 após as tabelas
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Não preencher campos obrigatórios   e tentar cadastrar | Mensagem de erro solicitando o   preenchimento dos campos obrigatórios | NÃO | dados insuficientes foram fornecidos e mesmo assim o cadastro foi informado como "Aluno cadastrado com sucesso!".

## Tabela de decisão(Adicionar Aluno):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada(Devo cadastra   aluno?)
-- | -- | -- | -- | --
Todos os   dados são válidos | Sim | Cadastro realizado | - | Sim
Dados   obrigatórios ausentes | Não | Cadastro falha | "Preencher campos   obrigatórios" | Não
Dados   inválidos fornecidos | Não | Cadastro falha | "Dados inválidos   fornecidos" | Não

Print para o C1 Aluno cadastrado com sucesso porem não foi fornecido o número de filiado. 
![image](https://github.com/user-attachments/assets/edd872d2-9b96-473c-9b18-da3f3f313359)

Print para o C2 dados inválidos foram fornecidos e mesmo assim o cadastra foi informado como "Aluno cadastrado com sucesso!". 
![image](https://github.com/user-attachments/assets/357ec616-643f-41a8-b67d-6ce127e5d119)

Print para o C3 dados insuficientes foram fornecidos e mesmo assim o cadastro foi informado como "Aluno cadastrado com sucesso!".
![image](https://github.com/user-attachments/assets/1021190d-1a00-4d07-aebb-b462f44050b9)


# Teste: Buscar Aluno
Descrição
Este caso de uso testa a funcionalidade de busca de alunos já cadastrados no sistema.

## Cenário do teste(Buscar Aluno):


ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido de acordo com o esperado? | Observações
-- | -- | -- | -- | -- | --
C1 | Fluxo   Principal: Aluno encontrado | Buscar   por um aluno existente no sistema, fornecendo dados corretos (ex.: nome ou   número de filiado). | Dados   do aluno exibidos corretamente. | Parcialmente Sim | Busca do aluno realizada com sucesso se o nome completo for escrito ao escrever somente o primeiro nome o sistema não encontra.
C2 | Fluxo   Alternativo: Aluno não encontrado | Buscar por um aluno inexistente no sistema, fornecendo dados corretos (ex.: nome ou   número de filiado). | Mensagem   de "Aluno não encontrado" exibida. | NÃO | -



## Tabela de decisão(Buscar Aluno):


Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo exibir   aluno?)
-- | -- | -- | -- | --
Aluno   existe no sistema | Sim | Dados exibidos | - | Sim
Aluno não   existe no sistema | Não | Busca falha | "Aluno não encontrado" | Não


Print para o C1 Busca do aluno realizada com sucesso se o nome completo for escrito ao escrever somente o primeiro nome o sistema não encontra vide os 2 prints abaixo. 
Print 1 C1
![image](https://github.com/user-attachments/assets/8ea92175-52ee-4c5a-bdf7-7e9ce85161d8)
Print 2 C1
![image](https://github.com/user-attachments/assets/de8c0a72-7349-48f1-9032-1341ef45e2ac)


Print para o C2 Tentativa de Busca de um aluno inexistente realizada e nada é informada apenas não aparece a tabela de nomesvide os print abaixo. 
![image](https://github.com/user-attachments/assets/b0f6f563-1661-4f44-8c71-b909cbb90737)


# Teste: Atualizar Aluno
Descrição
Este caso de uso testa a atualização de dados de um aluno já cadastrado no sistema.

## Cenário do teste(Atualizar Aluno):


D do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido de acordo com o esperado? | Observações
-- | -- | -- | -- | -- | --
C1 | Fluxo   Principal: Atualização bem-sucedida | Atualizar   dados válidos de um aluno existente no sistema. | Dados   do aluno atualizados com sucesso. | Sim | Sucesso em todos os pontos!
C2 | Fluxo   Alternativo: Dados inválidos fornecidos | Tentar   atualizar os dados de um aluno com informações inválidas (ex.: CPF   incorreto). | Mensagem   de erro sobre os campos inválidos. | Não | A validação não é feita e é possível inserir dados inválidos.
C3 | Fluxo   Alternativo: Dados obrigatórios ausentes | Tentar   atualizar os dados do aluno deixando campos obrigatórios em branco. | Mensagem   de erro solicitando o preenchimento dos campos obrigatórios. | Não | O sistema permite deixar dados obrigatórios ausentes(em branco.)
C4 | Fluxo   Alternativo: Aluno não encontrado no sistema | Tentar   atualizar os dados de um aluno que não existe no sistema. | Mensagem   de "Aluno não encontrado". | Sim | Não é possível atualizar alunos inexistentes pois se faz necessário o clique na tabela de alunos para "acessa-los"



## Tabela de decisão(Atualizar Aluno):


Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo atualizar   aluno?)
-- | -- | -- | -- | --
Dados do   aluno são válidos | Sim | Atualização feita | - | Sim
Dados   obrigatórios ausentes | Não | Atualização falha | "Preencher campos   obrigatórios" | Não
Dados   inválidos fornecidos | Não | Atualização falha | "Dados inválidos   fornecidos" | Não
Aluno não   encontrado | Não | Atualização falha | "Aluno não encontrado" | Não


Prints para o C1 Atualizar aluno Ao inserir registro o aluno é informado (primeiro print) na tabela que pode ser selecionada para edição dos dados(segundo print) e informa que os dados foram atualizados com sucesso e no terceiro print vemos que os dados realmente foram atualizados. 
![image](https://github.com/user-attachments/assets/40e2f616-944f-465d-a2b9-44591db9d2da)
![image](https://github.com/user-attachments/assets/e99ee05d-31d3-4aee-a952-816c21faa8c4)
![image](https://github.com/user-attachments/assets/5293556a-ea2a-4e81-9c51-fe94ad935714)

Print para o C2 Atualizar aluno Ao inserir dados inválidos(CPF com caracteres alfabéticos) o sistema atualiza os dados mesmo assim
![image](https://github.com/user-attachments/assets/56a073a6-9b1c-4f24-aebf-6bb913f09dbe)

Print para o C3 Atualizar aluno Ao remover os dados obrigatorios (Nome e CPF) o sistema atualiza os dados mesmo assim e permite a atualização.
![image](https://github.com/user-attachments/assets/23bd8004-0c13-4a61-91bb-4ce3f4d05754)

Print para o C4 Atualizar aluno Não é possível atualizar alunos inexistentes.
![image](https://github.com/user-attachments/assets/3550ee87-2433-45e4-8f54-23c0107b8814)



# Teste: Adicionar Professor
Descrição
Este caso de uso testa o cadastro de um professor no sistema.

## Cenário do teste(Adicionar Professor):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido de acordo com o esperado? | Observações
-- | -- | -- | -- | -- | --
C1 | Fluxo   Principal: Cadastro bem-sucedido de um professor | Inserir   dados válidos no formulário de cadastro e concluir a operação. | Professor   cadastrado com sucesso; número de filiado gerado. | Parcialmente SIM | NOVO CADASTRO OK, CADASTRO DE ALUNO(não funciona)
C2 | Fluxo   Alternativo: Dados inválidos fornecidos | Inserir   dados inválidos (ex.: CPF incorreto) e tentar concluir o cadastro. | Mensagem   de erro sobre os campos inválidos; cadastro não realizado. | NÃO | O sistema não faz validação de dados.
C3 | Fluxo   Alternativo: Dados obrigatórios ausentes | Deixar   campos obrigatórios (ex.: nome ou CPF) em branco e tentar concluir o   cadastro. | Mensagem   de erro solicitando o preenchimento dos campos obrigatórios. | NÃO| NÃO OCORRE VERIFICAÇÃO DE PREENCHIMENTO NOS CAMPOS 
C4 | Fluxo   Alternativo: Busca de professor | Tentar   buscar um professor já existente no sistema. | Mensagem   de "professor não encontrado". | NÃO | BUSCA ABRE TELA DE DESNVOLVEDORES


## Tabela de decisão(Adicionar Professor):


ID do   Cenário | Descrição | Passos | Ação Realizada (Devo Adicionar Professor?)
-- | -- | -- | --
C1 | Fluxo Principal: Cadastro   bem-sucedido de um professor | Inserir dados válidos no   formulário de cadastro e concluir a operação. | Professor cadastrado com sucesso;   número de filiado gerado.
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos (ex.: CPF   incorreto) e tentar concluir o cadastro. | Mensagem de erro sobre os campos   inválidos; cadastro não realizado.
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios (ex.:   nome ou CPF) em branco e tentar concluir o cadastro. | Mensagem de erro solicitando o   preenchimento dos campos obrigatórios.
C4 | Fluxo Alternativo: Busca de professor | Tentar Buscar um professor já existente no sistema ou inexistente. | Mensagem de "Professor encontrado ou não".

Prints para o C1 Adicionar professor Ao tentar realizar o cadastro de um aluno como professor o sistema não puxa nenhum aluno já cadastrado para tal primeiro print e ao invés disso puxa os professores que já estão cadastrados. porém ao realizar o cadastro de um professor que não tem cadastro uma nova janela é aberta para tal e o cadastro se faz possível segundo print.
print 1 
![image](https://github.com/user-attachments/assets/95dde9d8-b6ca-4dd9-9b10-9295b5b693bf)
print 2
![image](https://github.com/user-attachments/assets/448d337f-0b16-456f-beb4-0135aed337ff)

Print para o C2 Atualizar Professor -  mesmo inserindo dados inválidos em todo o cadastro do professor (Nome, CPF, registro, e-mail, data de nascimento e endereço) o sistema realiza o cadastro do professor.
![image](https://github.com/user-attachments/assets/ef089091-90ba-453e-9e28-55ee090023b8)

Prints para o C3 Atualizar Professor é possível realizar o cadastro do professor sem inserir nenhum dado, ou seja todos os dados(obrigatórios ou não) ausentes.
![image](https://github.com/user-attachments/assets/0f37df45-f848-44bc-a529-312a8fca248a)

Prints para o C4 Atualizar Professor ao tentar realizar a busca do professor REGISTRO 4 PRIMEIRO PRINT a tela de desenvolvedores foi aberta e nao houve busca PRINT 2 DA TELA DE RETORNO
![image](https://github.com/user-attachments/assets/7847c1cc-5ce6-4641-930a-1770ec10c3eb)
![image](https://github.com/user-attachments/assets/9cfe569f-c0d6-4774-b939-d93f3bb5dc5e)


# Teste: Buscar Professor
Descrição
Pesquisa por professores cadastrados no sistema.


## Cenário do teste(Buscar Professor):

D do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Professor   encontrado | Inserir dados válidos sobre um   professor já cadastrado e realizar a busca. | Dados do professor exibidos   corretamente. | Dados exibidos corretamente. | Sim | -
C2 | Fluxo Alternativo: Nenhum   professor encontrado | Buscar por um professor   inexistente no sistema. | Mensagem de erro: "Nenhum   professor encontrado". | Mensagem de erro exibida. | Sim | -


## Tabela de decisão(Buscar Professor):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo exibir   professor?)
-- | -- | -- | -- | --
Professor   encontrado | Sim | Dados exibidos | - | Sim
Professor   não encontrado | Não | Busca falha | "Nenhum professor   encontrado" | Não




print 1 ao abrir a busca de professores
![image](https://github.com/user-attachments/assets/7d450d76-c37a-4f03-82d6-5a9c274eb4dc)
![image](https://github.com/user-attachments/assets/fdf56999-95e9-4990-a16f-45c1ac91f158)
print 2 ao buscar pelo registro

Prints para o C4 Atualizar Professor ao tentar realizar a busca do professor REGISTRO 4 PRIMEIRO PRINT a tela de desenvolvedores foi aberta e nao houve busca PRINT 2 DA TELA DE RETORNO



# Teste: Atualizar Professor
Descrição
Atualiza os dados pessoais de um professor previamente cadastrado no sistema.
## Cenário do teste(Atualizar Professor):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Atualização   bem-sucedida de um professor | Inserir dados válidos de um   professor já cadastrado e realizar a atualização. | Dados do professor atualizados com   sucesso. | Dados atualizados com sucesso. | Sim | -
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos ao   atualizar os dados do professor. | Mensagem de erro: "Dados   inválidos fornecidos". | Mensagem de erro exibida. | Sim | -
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios em   branco ao tentar atualizar os dados. | Mensagem de erro: "Preencher   campos obrigatórios". | Mensagem de erro exibida. | Sim | -
C4 | Fluxo Alternativo: Professor não   encontrado | Tentar atualizar um professor   inexistente no sistema. | Mensagem de erro: "Professor   não encontrado". | Mensagem de erro exibida. | Sim | -




## Tabela de decisão(Atualizar Professor):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo atualizar   professor?)
-- | -- | -- | -- | --
Dados   válidos fornecidos | Sim | Atualização realizada | - | Sim
Dados   inválidos fornecidos | Não | Atualização falha | "Dados inválidos   fornecidos" | Não
Dados   obrigatórios ausentes | Não | Atualização falha | "Preencher campos   obrigatórios" | Não
Professor   não encontrado | Não | Atualização falha | "Professor não   encontrado" | Não




#PRINTS PRINTS PRINTS
Prints para o C4 Atualizar Professor ao tentar realizar a busca do professor REGISTRO 4 PRIMEIRO PRINT a tela de desenvolvedores foi aberta e nao houve busca PRINT 2 DA TELA DE RETORNO



# Teste: Adicionar Entidade
Descrição
Registrar uma Entidade no sistema.
## Cenário do teste(Adicionar Entidade):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Cadastro   bem-sucedido de uma entidade | Inserir dados válidos sobre uma   nova entidade e realizar o cadastro. | Entidade cadastrada com sucesso. | Entidade cadastrada com sucesso. | Sim | -
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos sobre a   entidade e tentar realizar o cadastro. | Mensagem de erro: "Dados   inválidos fornecidos". | Mensagem de erro exibida. | Sim | -
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios em   branco ao tentar cadastrar a entidade. | Mensagem de erro: "Preencher   campos obrigatórios". | Mensagem de erro exibida. | Sim | -




## Tabela de decisão(Adicionar Entidade):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo cadastrar   entidade?)
-- | -- | -- | -- | --
Dados   válidos fornecidos | Sim | Cadastro realizado | - | Sim
Dados   inválidos fornecidos | Não | Cadastro falha | "Dados inválidos   fornecidos" | Não
Dados   obrigatórios ausentes | Não | Cadastro falha | "Preencher campos   obrigatórios" | Não



#PRINTS PRINTS PRINTS
Prints para o C4 Atualizar Professor ao tentar realizar a busca do professor REGISTRO 4 PRIMEIRO PRINT a tela de desenvolvedores foi aberta e não houve busca PRINT 2 DA TELA DE RETORNO



# Teste: Buscar Entidade
Descrição
## Cenário do teste(Buscar Entidade):
ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Entidade   encontrada | Inserir dados válidos sobre uma   entidade e realizar a busca. | Dados da entidade exibidos   corretamente. | Dados exibidos corretamente. | Sim | -
C2 | Fluxo Alternativo: Nenhuma   entidade encontrada | Buscar por uma entidade   inexistente no sistema. | Mensagem de erro: "Nenhuma   entidade encontrada". | Mensagem de erro exibida. | Sim | -
C3 | Fluxo Alternativo: Dados   insuficientes fornecidos | Deixar de fornecer dados   suficientes para realizar a busca (ex.: nome incompleto ou dados incorretos). | Mensagem de erro:   "Informações insuficientes para busca". | Mensagem de erro exibida. | Sim | -


## Tabela de decisão(Buscar Entidade):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo exibir   entidade?)
-- | -- | -- | -- | --
Entidade   encontrada | Sim | Dados exibidos | - | Sim
Entidade   não encontrada | Não | Busca falha | "Nenhuma entidade   encontrada" | Não
Dados   insuficientes fornecidos | Não | Busca falha | "Informações insuficientes   para busca" | Não





#PRINTS PRINTS PRINTS
Prints para o C4 Atualizar Professor ao tentar realizar a busca do professor REGISTRO 4 PRIMEIRO PRINT a tela de desenvolvedores foi aberta e nao houve busca PRINT 2 DA TELA DE RETORNO


# Teste: Atualizar Entidade
Descrição
Atualiza os dados de uma Entidade previamente cadastrada no sistema.
## Cenário do teste(Atualizar Entidade):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Atualização   bem-sucedida de uma entidade | Inserir dados válidos de uma   entidade já cadastrada e realizar a atualização. | Dados da entidade atualizados com   sucesso. | Dados atualizados com sucesso. | Sim | -
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos ao   atualizar a entidade. | Mensagem de erro: "Dados   inválidos fornecidos". | Mensagem de erro exibida. | Sim | -
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios em   branco ao tentar atualizar os dados. | Mensagem de erro: "Preencher   campos obrigatórios". | Mensagem de erro exibida. | Sim | -
C4 | Fluxo Alternativo: Entidade não   encontrada | Tentar atualizar uma entidade   inexistente no sistema. | Mensagem de erro: "Entidade   não encontrada". | Mensagem de erro exibida. | Sim | -


## Tabela de decisão(Atualizar Entidade):


Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo atualizar   entidade?)
-- | -- | -- | -- | --
Dados   válidos fornecidos | Sim | Atualização realizada | - | Sim
Dados   inválidos fornecidos | Não | Atualização falha | "Dados inválidos   fornecidos" | Não
Dados   obrigatórios ausentes | Não | Atualização falha | "Preencher campos   obrigatórios" | Não
Entidade   não encontrada | Não | Atualização falha | "Entidade não   encontrada" | Não



#PRINTS PRINTS PRINTS
Prints para o C4 Atualizar Professor ao tentar realizar a busca do professor REGISTRO 4 PRIMEIRO PRINT a tela de desenvolvedores foi aberta e nao houve busca PRINT 2 DA TELA DE RETORNO

