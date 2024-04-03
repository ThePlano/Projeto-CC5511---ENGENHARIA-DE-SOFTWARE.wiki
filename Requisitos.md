## Requisitos Funcionais (RF)

### RF01: Cadastro e armazenamento de dados
- O sistema deve realizar o cadastro e armazenar os dados em um banco de dados.

### RF02: Geração de email de confirmação
- O sistema deve gerar um email de confirmação.

### RF03: Resgate de dados da conta Google do cliente
- O sistema deve resgatar os dados da conta Google do cliente.

### RF04: Compatibilidade de email e senha
- O sistema deve fazer compatibilidade de email e senha.

### RF05: Busca de prestadores de serviço
- O sistema deve fazer uma busca de prestadores de serviço de acordo com o filtro realizado pelo cliente.

### RF06: Mostrar informações de perfil
- O sistema deve mostrar as informações do perfil do prestador de serviço e do cliente.

### RF07: Geração e envio de proposta
- O sistema deve gerar uma proposta (caixa de texto) e enviar para o prestador de serviço.

### RF08: Confirmação do serviço
- O sistema deve fazer a confirmação do serviço.

### RF09: Comunicação entre cliente e prestador de serviço
- O sistema deve fazer a comunicação entre o cliente e o prestador de serviço.

### RF10: Informar status do pagamento
- O sistema deve informar o status do pagamento.

### RF11: Verificação de dados de pagamento
- O sistema deve verificar dados enviados pelo cartão/plataforma de pagamento.

### RF12: Espera de retorno da agência financeira
- O sistema deve esperar um retorno da agência financeira sobre a aprovação do pagamento.

### RF13: Recebimento dos dados de pagamento do cliente
- O sistema deve receber os dados de pagamento do cliente para continuação do processo.

### RF14: Aviso sobre status do pagamento
- O sistema deve avisar o cliente sobre o status do pagamento.

### RF15: Emissão de nota fiscal
- O sistema deve emitir a nota fiscal.

### RF16: Disponibilização da nota para os usuários
- O sistema deve disponibilizar a nota para os usuários.

### RF17: Recebimento de avaliação do usuário
- O sistema deve receber a avaliação do usuário.

### RF18: Associação da avaliação ao prestador de serviço
- O sistema deve associar a avaliação ao prestador de serviço.

### RF19: Geração de suporte ticket para reclamação
- O sistema deve gerar o suporte ticket referente a uma reclamação.

### RF20: Mostrar mensagens do cliente sobre a reclamação
- O sistema vai mostrar as mensagens do cliente sobre a reclamação.

### RF21: Mostrar resultado da reclamação
- O sistema vai mostrar o resultado da reclamação.

### RF22: Cálculo de ganhos para usuários/prestadores
- O sistema vai calcular o quanto cada usuário/prestador de serviço deve ganhar.

### RF23: Envio de notificação sobre disponibilidade do dinheiro
- O sistema deve enviar e notificar quando estará disponível o dinheiro.

### RF24: Geração de relatório sobre as vendas
- O sistema deve gerar um relatório sobre as vendas.

### RF25: Armazenamento do histórico de transições
- O sistema deve guardar o histórico de todas as transações no banco de dados.

## Requisitos Não Funcionais (RNF)

### Qualidade de Software

#### RNF01: Portabilidade
- As plataformas devem ser feitas em React Native para que o aplicativo possa ser executado em diferentes plataformas mobile e web, tendo um desenvolvimento multiplataforma para Android e iOS de forma constante e independente da plataforma.

#### RNF02: Usabilidade do aplicativo
- O usuário (cliente e prestador de serviço) deve saber usar a plataforma com todas as opções e funções dentro de 1 a 3 minutos. Isso será alcançado através de um pequeno treinamento pelo aplicativo, mostrando o que cada ícone faz na aplicação, com áudio e descrição escrita.

#### RNF03: Desempenho
- O sistema deve ser capaz de lidar com um grande volume de transações simultâneas, garantindo tempos de resposta rápidos de no máximo 200 ms (milissegundos) para solicitações de serviços e atualizações.

#### RNF04: Manutenibilidade
- O código-fonte do aplicativo deve ser modular e bem documentado, seguindo os padrões do IEEE STD 830-1988, facilitando a manutenção contínua e a introdução de novos recursos no futuro.

### Restrições de Software

#### RNF05: Restrição de rede
- O aplicativo terá uma largura de banda mínima necessária para suportar as operações do aplicativo.
- O aplicativo terá um tempo máximo permitido para que os dados sejam transmitidos na rede.
- O aplicativo terá protocolos de comunicação que serão utilizados para a troca de dados no sistema.
- O aplicativo terá uso de medidas de segurança necessárias para proteger o aplicativo conforme PCI DSS.

#### RNF06: Restrição de hardware para o app
- O Aplicativo estará disponível para dispositivos Android e iOS, com versões posteriores ao Android: 9.0.0 e ao iOS: 15.7.9.
- Tendo disponibilidade de espaço na memória de 200 MB.
- Para o acesso é necessário conexão à internet.

#### RNF07: Restrição de segurança
- O aplicativo terá políticas de autenticação e autorização que controlam o acesso dos usuários aos recursos do sistema, garantindo que apenas os usuários autorizados tenham acesso ao aplicativo.
- Haverá limitação ao acesso físico aos servidores para alguns colaboradores.
- O algoritmo terá sua criptografia própria e protocolo ter o protocolo de segurança PCI DSS.
### Stakeholders:

#### Cliente:
- **Necessidades:**
  - Utilização fácil do aplicativo.
  - Requisição de serviços sem dificuldade.
  - Capacidade de cancelar serviços.
  - Preenchimento de avaliações sem dificuldades.

#### Prestador de serviço:
- **Necessidades:**
  - Utilização fácil do aplicativo.
  - Capacidade de visualizar e aceitar serviços solicitados pelos clientes.

#### Funcionários da empresa:
- **Necessidades:**
  - Capacidade de utilizar o aplicativo para fornecer suporte aos usuários.
  - Estudo e resolução de casos de reclamações dos clientes.
  - Oferecimento de suporte em geral aos usuários do aplicativo.

#### Gerente de projetos:
- **Necessidades:**
  - Visão geral do aplicativo.
  - Compreensão clara dos requisitos do projeto para transmitir aos desenvolvedores.
  - Capacidade de utilizar o aplicativo para gerenciar o projeto.
