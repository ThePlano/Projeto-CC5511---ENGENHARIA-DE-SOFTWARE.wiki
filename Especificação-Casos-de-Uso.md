
# UC - 03 Pesquisar por prestador de serviço

| Identificação                                      | UC - 03 Pesquisar por prestador de serviço                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Buscar um prestador de serviço|
|**Atores** <br>| Cliente|
|**Pré-condição** <br>| Estar logado na sua conta|
|**Pós-condição** <br>| Mandar uma proposta para o prestador de serviço|                                                   |
| **Fluxo Principal** |1. O cliente coloca as características físicas que deseja para um prestador de serviço<br>2. O cliente coloca a data na qual o serviço deverá ser realizado<br>3. O cliente coloca o horário no qual o serviço deverá ser realizado<br>4. O sistema faz uma busca no banco de dados pelo perfil escolhido pelo cliente<br>5. O sistema mostra as opções de prestador de serviço<br>6. O cliente seleciona um prestador de serviço para enviar uma proposta |
| **Fluxo Alternativo**<br> |1. O cliente busca pelo nome do prestador de serviço                                                            |
| **Fluxo de Exceção**<br> |1. O sistema não encontra nenhum prestador de serviço com as características selecionadas pelo cliente           |



# UC - 04 Solicitar proposta 

| Identificação                                      | UC - 04 Solicitar proposta                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Gerar uma proposta para o prestador de serviço|
|**Atores** <br>| Cliente/Prestador de serviço|
|**Pré-condição** <br>| Ter pesquisado e escolhido um prestador de serviço|
|**Pós-condição** <br>| Fazer o pagamento para a realização do serviço|                                                   |
| **Fluxo Principal** |1. O prestador de serviço recebe uma mensagem de disponibilidade com a data e horário do serviço a ser realizado<br>2. O prestador de serviço coloca que está disponível<br>3. O sistema permite que o cliente faça uma proposta para o prestador de serviço<br>4. O cliente escreve uma proposta para o prestador de serviço na caixa de texto<br>5. O cliente insere o valor proposto para o serviço<br>6. O sistema envia a proposta para o prestador de serviço<br>7. O prestador de serviço recebe a proposta e o valor proposto<br>8. O prestador de serviço aceita a proposta<br>9. O cliente e o prestador de serviço podem acessar o chat para conversar |
| **Fluxo Alternativo**<br> |1.1 O prestador de serviço coloca que não está disponível<br>1.2 O cliente busca por outro prestador de serviço e faz novamente o processo de pesquisar por um prestador de serviço (UC - 03)<br>2.1 O prestador de serviço não aceita a proposta<br>2.2 O cliente refaz a proposta para o prestador de serviço<br>2.3 O prestador de serviço aceita ou não a proposta |
| **Fluxo de Exceção**<br> |1. Nenhum prestador de serviço aceita a proposta do cliente |
