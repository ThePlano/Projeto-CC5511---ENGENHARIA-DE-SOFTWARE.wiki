# UC - 01 Realizar cadastro 

| Identificação                                      | UC - 01 Realizar cadastro                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Realizar cadastro na plataforma|
|**Atores** <br>| Cliente e Prestador de serviço|
|**Pré-condição** <br>| Não há|
|**Pós-condição** <br>| Armazenamento dos dados dos usuários, concedendo acesso a plataforma|                                                   |
| **Fluxo Principal** |1. O Cliente ou o Prestador de Serviço, adentra a seção de cadastramento<br>2. O sistema irá requisitar os dados do usuário (E-mail, nome, senha, CPF)<br>3. O sistema pede dados específicos do tipo de usuário (Prestador de Serviço ou Cliente)<br>4. O Cliente ou Prestador preenche o formulário de Perfil<br>5. O Sistema valida e armazena os dados do usuário<br>6. O Sistema envia uma solicitação de verificação no e-mail do usuário<br>7. O usuário verifica a solicitação no e-mail<br> 8. O Sistema recebe a resposta da verificação e confirma o cadastramento do usuário |
| **Fluxo Alternativo**<br> |2a1.1 Usuário informa dados a partir da conta do Google<br>2a1.2 Retorna ao passo 2 do fluxo principal |
| **Fluxo de Exceção**<br> |4e1.1. O usuário não finaliza o preenchimento das caixas de texto de acordo com o requisitado<br>4e1.2. O Sistema informa que os dados não foram completamente preenchidos<br>4e1.3. Retorna ao passo 2 do Fluxo Principal<br>5e1.1. O Cliente preenche dados incorretos (e-mail inexistente e/ou senha muito fraca)<br>5e1.2. O Sistema informa que os dados do cliente não condizem com o requerido<br>5e1.3. O Cliente corrige os dados<br>5e1.4. Retorna ao passo 4 do Fluxo Principal  |



# UC - 01 Realizar cadastro 

| Identificação                                      | UC - 01 Realizar cadastro                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Realizar cadastro na plataforma|
|**Atores** <br>| Cliente e Prestador de serviço|
|**Pré-condição** <br>| Não há|
|**Pós-condição** <br>| Armazenamento dos dados dos usuários, concedendo acesso a plataforma|                                                   |
| **Fluxo Principal** |1. O Cliente ou o Prestador de Serviço, adentra a seção de cadastramento<br>2. O sistema irá requisitar os dados do usuário (E-mail, nome, senha, CPF)<br>3. O sistema pede dados específicos do tipo de usuário (Prestador de Serviço ou Cliente)<br>4. O Cliente ou Prestador preenche o formulário de Perfil<br>5. O Sistema valida e armazena os dados do usuário<br>6. O Sistema envia uma solicitação de verificação no e-mail do usuário<br>7. O usuário verifica a solicitação no e-mail<br> 8. O Sistema recebe a resposta da verificação e confirma o cadastramento do usuário |
| **Fluxo Alternativo**<br> |2a1.1 Usuário informa dados a partir da conta do Google<br>2a1.2 Retorna ao passo 2 do fluxo principal |
| **Fluxo de Exceção**<br> |4e1.1. O usuário não finaliza o preenchimento das caixas de texto de acordo com o requisitado<br>4e1.2. O Sistema informa que os dados não foram completamente preenchidos<br>4e1.3. Retorna ao passo 2 do Fluxo Principal<br>5e1.1. O Cliente preenche dados incorretos (e-mail inexistente e/ou senha muito fraca)<br>5e1.2. O Sistema informa que os dados do cliente não condizem com o requerido<br>5e1.3. O Cliente corrige os dados<br>5e1.4. Retorna ao passo 4 do Fluxo Principal  |



# UC - 03 Pesquisar por prestador de serviço

| Identificação                                      | UC - 03 Pesquisar por prestador de serviço                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Buscar um prestador de serviço|
|**Atores** <br>| Cliente|
|**Pré-condição** <br>| Estar logado na sua conta|
|**Pós-condição** <br>| Mandar uma proposta para o prestador de serviço|                                                   |
| **Fluxo Principal** |1. O cliente coloca as características físicas que deseja para um prestador de serviço<br>2. O cliente coloca a data na qual o serviço deverá ser realizado<br>3. O cliente coloca o horário no qual o serviço deverá ser realizado<br>4. O sistema faz uma busca no banco de dados pelo perfil escolhido pelo cliente<br>5. O sistema mostra as opções de prestador de serviço<br>6. O cliente seleciona um prestador de serviço para enviar uma proposta |
| **Fluxo Alternativo**<br> |A1.1 O cliente busca pelo nome do prestador de serviço                                                            |
| **Fluxo de Exceção**<br> |E5.1 O sistema não encontra nenhum prestador de serviço com as características selecionadas pelo cliente           |



# UC - 04 Solicitar proposta 

| Identificação                                      | UC - 04 Solicitar proposta                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Gerar uma proposta para o prestador de serviço|
|**Atores** <br>| Cliente e prestador de serviço|
|**Pré-condição** <br>| Ter pesquisado e escolhido um prestador de serviço|
|**Pós-condição** <br>| Fazer o pagamento para a realização do serviço|                                                   |
| **Fluxo Principal** |1. O prestador de serviço recebe uma mensagem de disponibilidade com a data e horário do serviço a ser realizado<br>2. O prestador de serviço coloca que está disponível<br>3. O sistema permite que o cliente faça uma proposta para o prestador de serviço<br>4. O cliente escreve uma proposta para o prestador de serviço na caixa de texto<br>5. O cliente insere o valor proposto para o serviço<br>6. O sistema envia a proposta para o prestador de serviço<br>7. O prestador de serviço recebe a proposta e o valor proposto<br>8. O prestador de serviço aceita a proposta<br>9. O cliente e o prestador de serviço podem acessar o chat para conversar |
| **Fluxo Alternativo**<br> |A2.1 O prestador de serviço coloca que não está disponível<br>A2.2 O cliente busca por outro prestador de serviço e faz novamente o processo de pesquisar por um prestador de serviço (UC - 03)<br>A8.1 O prestador de serviço não aceita a proposta<br>A8.2 O cliente refaz a proposta para o prestador de serviço<br>A8.3 O prestador de serviço aceita ou não a proposta |
| **Fluxo de Exceção**<br> |E8.1 Nenhum prestador de serviço aceita a proposta do cliente |



# UC - 05 Visualizar status 

| Identificação                                      | UC - 05 Visualizar status                                                                                                             |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Visualizar status de pagamento|
|**Atores** <br>| Cliente e prestador de serviço|
|**Pré-condição** <br>| O cliente e o prestador de serviço devem estar logados|
|**Pós-condição** <br>| O cliente e o prestador de serviço devem ter acesso aos dados sobre o andamento do pagamento|                                                   |
| **Fluxo Principal** |1. O cliente acessa página status do aplicativo |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |Não há |



# UC - 06 Pagar

| Identificação                                      | UC - 06 Pagar                                                                                                             |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Pagamento do serviço|
|**Atores** <br>| Cliente|
|**Pré-condição** <br>| O cliente deve estar logado|
|**Pós-condição** <br>| O processamento do pagamento aparecerá no visualizar status, mostrando se o pagamento ocorreu com sucesso até o prestador de serviço|                                                   |
| **Fluxo Principal** |1. Após fechar o contrato entre cliente e prestador de serviço vai aparecer o pagamento<br>2. O cliente coloca os dados de pagamento na guia de pagamento<br>3. O sistema atualiza a página de pagamento para o cliente e o funcionário<br>4. O sistema mostra o status de pagamento para o cliente e prestador de serviço conforme as atualizações |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |E1.1 O meio de pagamento falha no pagamento<br>E1.2 O sistema deve informar que ocorreu um erro no pagamento e solicita outro meio de pagamento<br>E2.1 O meio de pagamento está incorreto<br>E2.2 O sistema deve informar que o pagamento está incorreto e que o cliente deve revisar os dados do pagamento<br>E2.3 O cliente edita os dados do pagamento<br>E2.4 Retorno para o fluxo principal |



# UC - 07 Avaliar 

| Identificação                                      | UC - 07 Avaliar                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Avaliar um item específico|
|**Atores** <br>| Cliente|
|**Pré-condição** <br>| 1. O usuário deve estar logado no sistema<br>2. O item a ser avaliado deve existir no sistema|
|**Pós-condição** <br>| 1. A avaliação do item é registrada no sistema, associada ao usuário que a forneceu<br>2. A média das avaliações pode ser atualizada para refletir a nova avaliação do item|                                                   |
| **Fluxo Principal** |1. O caso de uso começa quando o usuário decide avaliar um item<br>2. O sistema exibe o item que o usuário deseja avaliar<br>3. O usuário fornece uma pontuação para o item<br>4. O usuário pode fornecer um comentário opcional para justificar sua avaliação<br>5. O sistema registra a avaliação do usuário junto com o seu identificador |
| **Fluxo Alternativo**<br> |A5.1 Avaliação não fornecida: se o usuário decidir não fornecer uma avaliação, o sistema registra apenas a pontuação<br>A5.2 Comentário não fornecido: se o usuário decidir não fornecer um comentário, o sistema registra apenas a pontuação e termiona o caso de uso<br>A2.1 Item não encontrado: se o item não puder ser encontrado no sistema, uma mensagem de erro é exibida e o caso de uso termina |
| **Fluxo de Exceção**<br> |E1.1 O sistema exibe uma mensagem de erro<br>E1.2 O caso de uso é encerrado  |



# UC - 08 Estudar casos de avaliação 

| Identificação                                      | UC - 08 Estudar casos de avaliação                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Analisar cada caso de avaliação|
|**Atores** <br>| Suporte|
|**Pré-condição** <br>| Existir uma avaliação no sistema|
|**Pós-condição** <br>| Enviar o faturamento para as partes envolvidas, prestador de serviço e a empresa|                                                   |
|**Fluxo Principal** |1. O suporte visualiza a avaliação<br>2. O suporte estuda o caso de avaliação<br>3. O suporte libera o lucro para o prestador de serviço e o faturamento da empresa  |
| **Fluxo Alternativo**<br> |A3.1 O suporte estuda a reclamação realizada pelo cliente<br>A3.2 O suporte decide se haverá devolução total ou parcial do dinheiro para o cliente<br>A3.3 O suporte comunica o cliente e o prestador de serviço sobre o caso de reclamação  |
| **Fluxo de Exceção**<br> |E1.1 O cliente cancela a reclamação |
