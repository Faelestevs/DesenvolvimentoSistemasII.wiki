# Introdução

Este repositório abrange todos os requisitos levantados com base nas histórias discutidas durante o processo de modelagem inicial do sistema, com base no ponto de vista do usuário. Adicionalmente, foram inseridos requisitos de sistema levantados durante o andamento do projeto, ou seja, que não estão especificados no caso de uso principal.

## Funcional

### Característica

#### Prioridade Alta:

- Toda operação dentro do sistema deve oferecer um feedback ao usuário ao realizar uma requisição (tela de carregamento), envio de dados e cancelamento de operações.
- O sistema deve armazenar dados de desempenho dos funcionários, como a quantidade de serviços realizados e vendas efetuadas para cálculo da comissão.
- **Cancelamento e Reembolso:** Implementar uma funcionalidade de cancelamento e reembolso automático, onde o operador pode selecionar transações realizadas e, se necessário, estornar o valor diretamente pela interface.
- Caso o prazo do serviço seja extrapolado, o serviço em questão deve obter prioridade sobre os demais.

#### Prioridade Média:

- O sistema deve notificar quando algum serviço tiver o prazo de realização extrapolado.

#### Prioridade Baixa:

- **Gestão de Descontos Personalizados:** O sistema pode permitir a criação de regras de desconto com base em critérios como volume de compra, cliente específico ou período de promoção, facilitando a aplicação de condições especiais na tela de cobrança.

## Capacidades

### Prioridade Alta:

- Quando um pagamento via PIX ocorrer, o sistema deve informar a falha ou sucesso da transação na tela ao Operador.
- **Histórico de Transações:** Oferecer uma tela onde o operador ou administrador possa visualizar o histórico completo de transações de pagamento, incluindo sucesso, falha e detalhes de cada operação.
- **Integração com Fiscalização Eletrônica:** Caso o sistema precise de emissão de notas fiscais, seria interessante integrá-lo a um serviço de emissão de NFe (Nota Fiscal Eletrônica), automaticamente gerando documentos fiscais após o pagamento.

### Prioridade Média:

- O sistema de agenda deve impedir que um serviço sobreponha o outro sem antes alterar os dados de horário de ambos.
- Caso o cliente tenha qualquer tipo de problema durante o atendimento, ele pode solicitar o reembolso.

## Segurança

### Prioridade Alta:

- **Autenticação de Usuário:** Implementar um sistema de login seguro que permita o controle de acesso baseado em funções. Usuários, como operadores, administradores e gerentes, podem ter permissões diferentes dentro do sistema.
- **Auditoria e Logs de Sistema:** Registrar todas as ações feitas no sistema, como operações de pagamento, geração de QRCodes e trocas de formas de pagamento, para auditoria futura e análise de segurança.
- Caso o sistema tenha alguma atividade não autorizada, deve notificar o usuário ou gestor sobre a tentativa não permitida (Exemplo: saque ou estorno não autorizado).
- Caso operador seja desligado, é necessário excluir seu login do sistema.
- Cargos de maior nível necessitam de autenticação de dois fatores, pois gerenciamento do sistema exige nível maior.

## Não Funcional

### Fatores Humanos

#### Prioridade Baixa:

- Os formulários devem alertar o usuário pela falta de preenchimento ou inserção incorreta de dados dentro dos campos por artefatos visuais, como mudança de cor do campo e mensagem de alerta.
- O sistema de estoque deve exibir os itens esgotados do estoque com cores mais vivas e ordenados primeiro para facilitar a visualização.
- Para o gestor, o sistema deve abranger a visualização no dispositivo celular, uma vez que ele possa não estar na oficina, mas deseja gerenciar algo.

### Recurso de Ajuda

#### Prioridade Baixa:

- **Integração com APIs Bancárias:** Melhorar a integração com sistemas bancários e de pagamento, permitindo o acompanhamento direto do status das transações (inclusive PIX) em tempo real e automatizando a conciliação bancária.

### Desempenho

#### Prioridade Média:

- O cálculo dos serviços na tela de pagamento deve ser exibido imediatamente no campo valor total.

### Segurança

#### Prioridade Alta:

- O sistema necessita de diferentes níveis de acesso dependendo do cargo do usuário.

### Facilidade de Adaptação

#### Prioridade Alta:

- O sistema deve possuir uma guia, FAQ ou documentação de dúvidas para que novos operadores tenham orientação.

## Regras de Negócio

![image](https://github.com/user-attachments/assets/bd2b5078-a3b4-4236-985f-1b6e61988f98)

## Documento em PDF

[Doc DSII.pdf](https://github.com/user-attachments/files/17052087/Doc.DSII.pdf)

