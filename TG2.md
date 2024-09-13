## Modelo de Domínio

![Diagrama de Dominio](https://github.com/user-attachments/assets/bc22c244-ef3d-4590-a8de-0f5267cc7a6b)


## Modelagem de Projeto

![Diagrama de Domínio com contornos](https://github.com/user-attachments/assets/a6f54545-58eb-4671-a310-11ae0e705d41)
_Diagrama de Domínio com contornos representando os padrões utilzados._

![padroesUsados](https://github.com/user-attachments/assets/b4e200a7-59d9-45ec-96a4-332d3d354291)
_Padrões utilizados para a modelagem de domínio._

Nas imagens acima podemos comparar os modelos de domínio por meio dos contornos em cores variadas. 

1 - Em azul é demarcado uma padrão que mostra a interação entre dois atores para a realização de uma ação, que no caso descrito é a geração de um "Orçamento" para obter o valor total de vários serviços. 

2 - Em vermelho representa o processo envolvido com o reparo de alguma coisa, que demanda tempo e um profissional para realizar o conserto. No nosso caso é o reparo de um veículo, que é inspecionado por um Mecânico e o mesmo lista os serviços que devem ser realizados. Uma alteração foi realizada com a classe "LogReparo", que decidimos fundir com o "EventoReparo" para formar a "AgendaReparo".

3 - Em verde é representado a ação do Cliente pagar um orçamento que é composto por uma "ListaServicos", o padrão utilizado foi alterado de contexto para se enquadrar melhor ao projeto do Sistema da Oficina Mecânica, enquanto o outro foi utilizado para representar uma compra online. 

A relação entre Mecânico e Estoque e as interações do Gerente foram introduzidas tomando como base os Casos de Uso que foram apresentados na página anterior.

## Prototipação

![Telas](https://github.com/user-attachments/assets/7690e76d-2022-4b91-a8a5-f6e4570ac68e)



### Link do protótipo no Figma para analisar a navegação:
https://www.figma.com/design/LzmYiOiGaachwI01ZMtpQb/TG2?node-id=0-1&t=DulAmVPFRtYnTejZ-1

# Mecânico
## Tela 1 - Mecânico: Opções de operação
Esta é a tela inicial que será exibida ao Mecânico que acessar o sistema.
![image](https://github.com/user-attachments/assets/0a3dc35e-51d9-400d-a8c0-1d189e1c9ca7)

## Tela 2 - Mecânico: Adicionar serviço
Nesta tela é exibido um formulário que o Mecânico deverá preencher as informações e serviços a serem realizados para montagem do futuro orçamento.
![image](https://github.com/user-attachments/assets/bc53936e-6774-4279-9d74-f82ca181ce90)

## Tela 3 - Mecânico: Serviços pendentes naquela data.
Nesta tela o Mecânico terá acesso a lista de veículos a serem reparados, exibindo as características do veículo, informações do dono e os serviços a serem realizados, a cada serviço realizado, ele pode remover da lista ao pressionar o botão concluir.
![image](https://github.com/user-attachments/assets/2b0a0c6f-ce3b-41af-9967-497f4182965c)

# Gerente
## Tela 1 - Gerente: Opções de operação
Esta é a tela inicial que será exibida ao Gerente.
![image](https://github.com/user-attachments/assets/1527c15b-9cd8-43b2-85ea-3fc54194f5ba)

## Tela 2 - Gerente: Agenda de serviços
Nesta tela o Gerente terá o poder de modificar a data e horário dos serviços de cada um dos Mecânicos da oficina e visualizar as informações de cada serviço.
![image](https://github.com/user-attachments/assets/0f713ebf-6ca4-40a1-851f-bfd861a1b286)

## Tela 3 - Gerente: Estoque de Peças
Nesta tela o Gerente terá a visão geral dos itens armazenados em seu estoque, essa tela também apresenta uma ferramenta de filtros para oferecer uma melhor pesquisa.
![image](https://github.com/user-attachments/assets/dc6b6405-9d0e-406b-b69e-dab34a56572c)

# Operador

## Tela 1 - Operador: Opções de operação
Esta é a tela inicial que será exibida ao operador.
![image](https://github.com/user-attachments/assets/5d9280c7-72fc-4c9e-af7b-e2128f1a34f2)

## Tela 2 - Operador: Pagamento
Nesta tela é exibido o resumo dos serviços a serem realizados, contando também com a quantidade de cada um, valor unitário e valor total a ser pago. O Operador poderá selecionar o método de pagamento de acordo com o escolhido pelo cliente.
![image](https://github.com/user-attachments/assets/2583edb9-1c1b-4e50-94a7-960868975dec)

## Tela 3 - Operador: Cadastrar Veículo
Nesta tela é exibido o formulário para o Operador preencher com os dados do cliente e do veículo a ser reparado.
![image](https://github.com/user-attachments/assets/8a50c624-7f75-4d72-b772-2323293c2cec)





