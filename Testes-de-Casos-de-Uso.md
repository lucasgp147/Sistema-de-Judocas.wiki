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
C2 | Fluxo   Alternativo: Aluno não encontrado | Buscar por um aluno inexistente no sistema, fornecendo dados corretos (ex.: nome ou   número de filiado). | Mensagem   de "Aluno não encontrado" exibida. | NÃO | Nenhuma mensagem é retornada ao faze consulta de aluno inexistente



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
C1 | Fluxo Principal: Professor   encontrado | Inserir dados válidos sobre um   professor já cadastrado e realizar a busca. | Dados do professor exibidos   corretamente. | Dados exibidos corretamente. | NÁO | Ao buscar pelo Registro FPIJ a busca não encontra mesmo o registro estando correto e cadastrado já ao buscar pelo nome abreviado acontece a mesma coisa de busca por aluno não encontra, só encontra ao buscar pelo nome completamente preenchido.
C2 | Fluxo Alternativo: Nenhum   professor encontrado | Buscar por um professor   inexistente no sistema. | Mensagem de erro: "Nenhum   professor encontrado". | Mensagem de erro exibida. | Não | Ao buscar um professor inexistente no sistema nenhum aviso é dado pelo sistema apenas é atualizada para uma tabela vazia que nem na "BUSCAR ALUNO"


## Tabela de decisão(Buscar Professor):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo exibir   professor?)
-- | -- | -- | -- | --
Professor   encontrado | Sim | Dados exibidos | - | Sim
Professor   não encontrado | Não | Busca falha | "Nenhum professor   encontrado" | Não



Prints para o C1 Buscar Professor Ao buscar pelo Registro FPIJ a busca não encontra mesmo o registro estando correto e cadastrado já ao buscar pelo nome abreviado acontece a mesma coisa de busca por aluno não encontra, só encontra ao buscar pelo nome completamente preenchido.
print 1 ao abrir a busca de professores

![image](https://github.com/user-attachments/assets/7d450d76-c37a-4f03-82d6-5a9c274eb4dc)

print 2 ao buscar pelo registro do professor
![image](https://github.com/user-attachments/assets/fdf56999-95e9-4990-a16f-45c1ac91f158)

print 3 ao buscar pelo nome escrito somente uma parte
![image](https://github.com/user-attachments/assets/4653a604-205b-450b-a0db-8d3229240887)

print 4 ao buscar pelo nome completo retorna com sucesso
![image](https://github.com/user-attachments/assets/18e52905-d975-4557-9656-28d0a2c00bff)


Prints para o C2 Buscar Professor Ao buscar um professor inexistente no sistema nenhum aviso é dado pelo sistema apenas é atualizada para uma tabela vazia que nem na "BUSCAR ALUNO"
![image](https://github.com/user-attachments/assets/12712e8b-0d2f-4890-a124-dbc38f4d7b47)


# Teste: Atualizar Professor
Descrição
Atualiza os dados pessoais de um professor previamente cadastrado no sistema.
## Cenário do teste(Atualizar Professor):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Atualização   bem-sucedida de um professor | Inserir dados válidos de um   professor já cadastrado e realizar a atualização. | Dados do professor atualizados com   sucesso. | Dados atualizados com sucesso. | Sim | Dados   do professor atualizados com sucesso. | Sim | Sucesso em todos os pontos!
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos ao   atualizar os dados do professor. | Mensagem de erro: "Dados   inválidos fornecidos". | Mensagem de erro exibida. | NÃO| A validação não é feita e é possível inserir dados inválidos.
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios em   branco ao tentar atualizar os dados. | Mensagem de erro: "Preencher   campos obrigatórios". | Mensagem de erro exibida. | NÃO | O sistema permite deixar dados obrigatórios ausentes(em branco.)
C4 | Fluxo Alternativo: Professor não   encontrado | Tentar atualizar um professor   inexistente no sistema. | Mensagem de erro: "Professor   não encontrado". | Mensagem de erro exibida. | Sim | Não é possível atualizar alunos inexistentes pois se faz necessário o clique na tabela de alunos para "acessa-los"


## Tabela de decisão(Atualizar Professor):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo atualizar   professor?)
-- | -- | -- | -- | --
Dados   válidos fornecidos | Sim | Atualização realizada | - | Sim
Dados   inválidos fornecidos | Não | Atualização falha | "Dados inválidos   fornecidos" | Não
Dados   obrigatórios ausentes | Não | Atualização falha | "Preencher campos   obrigatórios" | Não
Professor   não encontrado | Não | Atualização falha | "Professor não   encontrado" | Não


Prints para o C1 Atualizar Professor Ao selecionar atualizar professor e aberta a tela de edição dos dados e ao atualizar é realizada a atualização com sucesso
PRINT 1 PROFESSOR "123..."(NUMEROS) ATUALIZADO
![image](https://github.com/user-attachments/assets/b399856d-c9f7-40f3-bff3-e6ccdddedb9c)
Print 2 atualização bem sucedida
![image](https://github.com/user-attachments/assets/cce84df4-a324-4e7d-8f06-4dafccd8f1d0)

Prints para o C2 Atualizar Professor Ao INSERIR DADOS INVALIDOS atualizaNDO professor É aberta a tela de edição dos dados e ao atualizar é retornado "atualização com sucesso"
Print 1 Atualizando o professor ABCDEF
![image](https://github.com/user-attachments/assets/bfb50f1d-63ce-4b9a-8eff-f636fe4b133f)

Prints para o C3 Atualizar Professor O sistema permite deixar dados obrigatórios ausentes(em branco.)
Print 1 deixando o professor "@@!$@!!%%%" em branco(espaços obrigatório)
![image](https://github.com/user-attachments/assets/5d2fde48-f559-40d9-aa62-9821cd7c0803)

Prints para o C4 Atualizar Professor Não é possível atualizar alunos inexistentes pois se faz necessário o clique na tabela de alunos para "acessa-los"
![image](https://github.com/user-attachments/assets/05b3a3f8-1608-4e3c-9ea7-cf9f5feabc07)



# Teste: Adicionar Entidade
Descrição
Registrar uma Entidade no sistema.
## Cenário do teste(Adicionar Entidade):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Cadastro   bem-sucedido de uma entidade | Inserir dados válidos sobre uma   nova entidade e realizar o cadastro. | Entidade cadastrada com sucesso. | Entidade cadastrada com sucesso. | Sim | Sucesso ao adicionar entidade
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos sobre a entidade e tentar realizar o cadastro. | Mensagem de erro: "Dados   inválidos fornecidos". | Mensagem de erro exibida. | NÃO| O sistema não faz a validação de nenhum campo ao adicionar entidade
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios em   branco ao tentar cadastrar a entidade. | Mensagem de erro: "Preencher   campos obrigatórios". | Mensagem de erro exibida. | NÃO | O SISTEMA PERMITE A INSERÇÃO DE UMA ENTIDADE COM TODOS OS DADOS EM BRANCO, SEM VALIDAÇÃO DE CAMPOS OBRIGATÓRIOS.




## Tabela de decisão(Adicionar Entidade):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo cadastrar   entidade?)
-- | -- | -- | -- | --
Dados   válidos fornecidos | Sim | Cadastro realizado | - | Sim
Dados   inválidos fornecidos | Não | Cadastro falha | "Dados inválidos   fornecidos" | Não
Dados   obrigatórios ausentes | Não | Cadastro falha | "Preencher campos   obrigatórios" | Não



Prints para o C1 Adicionar Entidade
Print 1 entidade adicionada com sucesso
![image](https://github.com/user-attachments/assets/984dbf03-351d-4c4a-a836-bf2cad2ca8f1)
Print 2 confirmação da adição da entidade
![image](https://github.com/user-attachments/assets/05775976-83c9-466a-86d1-368ef28b34ae)


Prints para o C2 Adicionar Entidade Sistema não valida nenhum campo
print 1 todos os dados inseridos de maneira errada para verificação
![image](https://github.com/user-attachments/assets/6dc86be4-e68a-4335-ae12-88f11716408b)


Prints para o C3 Adicionar Entidade
Print 1 é inserida uma entidade com todos os dados em branco(obrigatórios e não obrigatórios)
![image](https://github.com/user-attachments/assets/267879bc-5378-4307-8cf4-f9cd060e0d02)


# Teste: Buscar Entidade
Descrição
## Cenário do teste(Buscar Entidade):
ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Entidade   encontrada | Inserir dados válidos sobre uma   entidade e realizar a busca. | Dados da entidade exibidos   corretamente. | Dados exibidos corretamente. | Parcialmente Sim | Sucesso Ao realizar a busca pela entidade com nome completo ela retorna sem problema mas ao realizar com apenas uma parte do nome a busca não é bem sucedida e nada é retornado.
C2 | Fluxo Alternativo: Nenhuma   entidade encontrada | Buscar por uma entidade   inexistente no sistema. | Mensagem de erro: "Nenhuma   entidade encontrada". | Mensagem de erro exibida. | Sim | Nenhum aviso é retornado mas ao consultarmos uma entidade inexistente uma tabela em branco é retornada pelo sistema
C3 | Fluxo Alternativo: Dados   insuficientes fornecidos | Deixar de fornecer dados   suficientes para realizar a busca (ex.: nome incompleto ou dados incorretos). | Mensagem de erro:   "Informações insuficientes para busca". | Mensagem de erro exibida. | NÃO| NENHUMA MENSAGEM DE ERRO É RETORNADA E NADA ACONTECE.


## Tabela de decisão(Buscar Entidade):

Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo exibir   entidade?)
-- | -- | -- | -- | --
Entidade   encontrada | Sim | Dados exibidos | - | Sim
Entidade   não encontrada | Não | Busca falha | "Nenhuma entidade   encontrada" | Não
Dados   insuficientes fornecidos | Não | Busca falha | "Informações insuficientes   para busca" | Não




Prints para o C1 Buscar Entidade
print 1 busca pelo nome abreviado(incompleto)
![image](https://github.com/user-attachments/assets/19a04d3c-d0e5-47da-b8d4-c710fffe2cc1)
Print 2 Busca pelo nome completo de uma entidade
![image](https://github.com/user-attachments/assets/4ee0eaed-a8bc-4daf-8340-19e2334ba4ae)

Prints para o C2 Buscar Entidade
Print 1 lista das entidade cadastradas
![image](https://github.com/user-attachments/assets/4ee0eaed-a8bc-4daf-8340-19e2334ba4ae)
Print 2 Entidade inexistente 
![image](https://github.com/user-attachments/assets/793b9e04-6c2d-41f3-9b95-a9eb8944e252)




Prints para o C3 Buscar Entidade
Print 1 buscar por entidade com dado em branco nada acontece!
![image](https://github.com/user-attachments/assets/aad40993-354b-45a5-bcbb-dd96b2e2016f)



# Teste: Atualizar Entidade
Descrição
Atualiza os dados de uma Entidade previamente cadastrada no sistema.
## Cenário do teste(Atualizar Entidade):

ID do   Cenário | Descrição | Passos | Resultado Esperado | Resultado Obtido | Resultado Obtido de acordo com o   esperado? | Observações
-- | -- | -- | -- | -- | -- | --
C1 | Fluxo Principal: Atualização   bem-sucedida de uma entidade | Inserir dados válidos de uma   entidade já cadastrada e realizar a atualização. | Dados da entidade atualizados com   sucesso. | Dados atualizados com sucesso. | Sim | Sucesso
C2 | Fluxo Alternativo: Dados inválidos   fornecidos | Inserir dados inválidos ao   atualizar a entidade. | Mensagem de erro: "Dados   inválidos fornecidos". | Mensagem de erro exibida. | NÃO| FOI POSSIVEL ALTERAR UMA ENTIDADE COM DADOS INVALIDOS
C3 | Fluxo Alternativo: Dados   obrigatórios ausentes | Deixar campos obrigatórios em   branco ao tentar atualizar os dados. | Mensagem de erro: "Preencher   campos obrigatórios". | Mensagem de erro exibida. | NÃO| Foi possível realizar a alteração dos dados da entidade ao deixar todos os dados em branco
C4 | Fluxo Alternativo: Entidade não   encontrada | Tentar atualizar uma entidade   inexistente no sistema. | Mensagem de erro: "Entidade   não encontrada". | Mensagem de erro exibida. | Sim | Sucesso impossível atualizar entidade inexistente por ter que escolher na tabela de entidades existentes qual entidade deseja alterar.


## Tabela de decisão(Atualizar Entidade):


Condição | Entrada Válida | Saída Esperada | Mensagem de Erro | Ação Realizada (Devo atualizar   entidade?)
-- | -- | -- | -- | --
Dados   válidos fornecidos | Sim | Atualização realizada | - | Sim
Dados   inválidos fornecidos | Não | Atualização falha | "Dados inválidos   fornecidos" | Não
Dados   obrigatórios ausentes | Não | Atualização falha | "Preencher campos   obrigatórios" | Não
Entidade   não encontrada | Não | Atualização falha | "Entidade não   encontrada" | Não


Prints para o C1 Atualizar Entidade 
Print1 entidade atualizada com sucesso.
![image](https://github.com/user-attachments/assets/3e6af4c3-ddba-413f-8ae3-4531d94d047c)


Prints para o C2 Atualizar Entidade 
Print 1 dados inválidos inseridos e mensagem "Entidade alterada com sucesso" retornada
![image](https://github.com/user-attachments/assets/74465a22-d4e2-49da-bd20-bb05ae04e49c)

Prints para o C3 Atualizar Entidade 
Print 1 alteração de entidade feita com dados em branco com sucesso 
![image](https://github.com/user-attachments/assets/14db18fb-7910-4999-9b9f-fcb10db6c8d2)

Prints para o C4 Atualizar Entidade 
Print 1 É possível realizar a alteração apenas das entidade listadas e já registradas.
![image](https://github.com/user-attachments/assets/d68883ab-e5ff-414f-9d33-d79d47c317be)


