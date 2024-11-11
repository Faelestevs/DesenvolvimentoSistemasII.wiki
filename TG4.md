# Diagrama de Sequência seguindo os princípios GRASP

![SDpagamentoGRASP - SDPagamentoGRASP (1)](https://github.com/user-attachments/assets/f0d4037d-3de9-442c-b8ff-dd3fe9cecb86)

## 1 - Criador

O princípio do Criador é aplicado na classe PagamentoController, pois ele é responsável
por manejar o processo de pagamento ao invocar métodos que acarretam na criação de
instâncias de OrdemServico e Pagamento com seus respectivos parâmetros, esse
processo em cascata elimina operações desnecessárias dentro do sistema. Na classe
ListaServicos, que também possui o princípio de criador, ela cria a classe OrdemServico
passando como parâmetro a lista de serviços já existente, não precisando com que
OrdemServico faça requisições para obter a lista de serviços.

## 2. Controlador
A classe PagamentoController atua como o controlador do sistema ao realizar as
delegações e a coordenação de todo o fluxo de operações.


## 3. Especialista da Informação

Cada classe dentro do diagrama está encarregada de suas respectivas responsabilidades
por meio da aplicação do princípio de Especialista, como: A classe ListaServico conhece a
lista de serviços, quantidade e valor de cada um deles, a classe OrdemServico conhece o
valor total da lista de serviços e a classe Pagamento conhece a forma de pagamento e o
valor da transação.

## 4. Alta Coesão e Baixo Acoplamento

Cada classe possui suas reponsabilidades bem definidas, não existindo sobrecargas. A
ListaServico foca em criar a OrdemServico, a OrdemServico calcula os valores e o
Pagamento em processar a transação. Deste modo, todas as classes precisam do
controlador para realizar as comunicações entre si.

## 5. Indireção

Ao utilizarmos o PagamentoController como intermediário o ator e as classes internas do
sistema, aplicamos o princípio de indireção. Pois, permitindo o Operador realize as
operações dentro do sistema sem precisar se comunicar diretamente com os objetos de
serviço ou pagamento torna o código mais simples e facilitando a sua manutenção.

## 6. Polimorfismo

No passo 12: a escolha da forma de pagamento, apesar de ser implícito, representa que a
forma de pagamento pode sofrer diversas variações (débito, crédito, dinheiro, PIX), que
podem ser implementadas como subclasses de uma classe abstrata ou uma interface.
Assim, aplicando o princípio de polimorfismo.

## 7. Variação Protegida

A adição de novos tipos de serviço ou forma de pagamento podem ser isolados, a criação
de uma interface para métodos de pagamento cria uma camada de abstração, que protege
o sistema de mudanças de implementação específica de pagamento.