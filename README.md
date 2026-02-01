# Order Management System

Sistema de gerenciamento de pedidos desenvolvido em **Java**, aplicando conceitos fundamentais de Orientação a Objetos como **Composição**, **Enumeradores** e **Encapsulamento**.

O objetivo do projeto é simular o processamento de um pedido de e-commerce, desde o cadastro do cliente até o cálculo final do carrinho de compras, gerando um sumário detalhado.

## Tecnologias e Conceitos Utilizados

- **Java 17+**
- **Composição de Objetos**:
    - Relação *Tem-um* (Order possui um Client)
    - Relação *Tem-muitos* (Order possui vários OrderItems)
- **Enumeradores (Enums)**: Controle de status do pedido (PENDING_PAYMENT, PROCESSING, etc.)
- **Listas (ArrayList)**: Manipulação dinâmica de itens no pedido.
- **Date & SimpleDateFormat**: Manipulação e formatação de datas.
- **StringBuilder**: Otimização na concatenação de strings para geração do sumário.

## Funcionalidades

- Cadastro de cliente (Nome, Email, Data de Nascimento).
- Criação de pedido com status definido via Enum.
- Adição dinâmica de múltiplos itens ao pedido.
- Cálculo automático de subtotais (Quantidade x Preço).
- Cálculo do valor total do pedido somando todos os itens.
- Exibição de sumário formatado no console.

## Estrutura do Projeto

O projeto segue uma arquitetura organizada em pacotes para separar responsabilidades:

- `application`: Contém a classe principal (Program.java) com a interação via console.
- `entities`: Contém as regras de negócio (Order, Client, Product, OrderItem).
- `entities.enums`: Contém os estados do pedido (OrderStatus).

## Exemplo de Uso

```text
Enter client data:
Name: Alex Green
Email: alex@gmail.com
Birth date (DD/MM/YYYY): 15/03/1985
Enter order data:
Status: PROCESSING
How many items to this order? 2
Enter #1 item data:
Product name: TV
Product price: 1000.00
Quantity: 1
Enter #2 item data:
Product name: Mouse
Product price: 40.00
Quantity: 2

ORDER SUMMARY:
Order moment: 31/01/2026 17:45:00
Order status: PROCESSING
Client: Alex Green (15/03/1985) - alex@gmail.com
Order items:
TV, $1000.00, Quantity: 1, Subtotal: $1000.00
Mouse, $40.00, Quantity: 2, Subtotal: $80.00
Total price: $1080.00

Desenvolvido por Jota.

Linkedin - https://www.linkedin.com/in/jotadevs/