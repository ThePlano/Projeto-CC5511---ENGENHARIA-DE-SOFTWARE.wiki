# UC - 03 Pesquisar por prestador de serviço

| **Identificação** | UC - 03 Pesquisar por prestador de serviço |
| **Função** | Buscar um prestador de serviço |
| **Atores** | Cliente |
| **Pré-condição** | Estar logado na sua conta |
| **Pós-condição** | Mandar uma proposta para o prestador de serviço |

| Fluxo | Descrição |
| --- | --- |
| **Fluxo Principal** | |
| 1 | O cliente coloca as características físicas que deseja para um prestador de serviço |
| 2 | O cliente coloca a data na qual o serviço deverá ser realizado |
| 3 | O cliente coloca o horário no qual o serviço deverá ser realizado |
| 4 | O sistema faz uma busca no banco de dados pelo perfil escolhido pelo cliente |
| 5 | O sistema mostra as opções de prestador de serviço |
| 6 | O cliente seleciona um prestador de serviço para enviar uma proposta |

| **Fluxo Alternativo** | Descrição |
| --- | --- |
| 1 | O cliente busca pelo nome do prestador de serviço |

| **Fluxo de Exceção** | Descrição |
| --- | --- |
| 1 | O sistema não encontra nenhum prestador de serviço com as características selecionadas pelo cliente |
