# Diagrama de Componentes

![SDpagamentoGRASP - Componentes](https://github.com/user-attachments/assets/d8367ec2-fe93-407a-9e35-d5fc68b0eeac)

### SGBD -> GerenciadorPagamento
O SGBD fornece dados para o GerenciadorPagamento, como os métodos de pagamento disponíveis e os preços de serviços e peças. Isso possibilita que o GerenciadorPagamento processe todas as transações.

### SGBD -> GerenciadorDadosVenda
O SGBD realiza o registro das vendas realizadas, armazenando detalhes dos produtos vendidos, valores, e datas das transações. Esse tipo de interação permite e garante que os dados da venda estejam atualizados e disponíveis para consultas futuras.

### SGBD -> EstoquePeças
O SGBD gerencia e armazena as informações sobre as peças disponíveis no estoque. Essa relação é essencial para manter um controle eficaz e atualizado do inventário e dos itens da oficina.

### SGBD -> GerenciadorServicos
O SGBD fornece ao GerenciadorServicos os detalhes sobre os serviços que podem ser realizados pela oficina, incluindo descrições, custos e tempo estimado do serviço. Além disso, permite a inclusão e o registro de novos serviços caso necessário.

### SGBD -> AutenticadorFuncionario
O SGBD fornece os dados de autenticação necessários para o AutenticadorFuncionario, permitindo que sejam realizados processos de login e verificação da validade das credenciais dos funcionários. Essa interação é fundamental para garantir a segurança e o controle do acesso.

### GerenciadorPagamento -> GerenciadorDadosVenda
O GerenciadorPagamento compartilha informações sobre métodos de pagamento e valores para que o GerenciadorDadosVenda possa concluir as vendas e registrar os dados de forma correta. Isso assegura que as transações sejam contabilizadas e aprovadas com as informações de pagamento corretas.
