Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como, por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de negócio (RNs) e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação da aplicação. A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo com a descrição abaixo:
 - Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados impreterivelmente.
 - Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.
 - Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

## 3.1 ATORES

| Ator |  Descrição |
|-----------------| ---------------|
| Administrador | Administração geral do sistema. |
| Estabelecimentos | Responsável pela disponibilização dos produtos na plataforma online.|
| Clientes/Usuários | Responsável pela compra dos produtos disponíveis na plataforma.|

## 3.2 REQUISITOS FUNCIONAIS

| [RF01] O sistema deve permitir o cadastro, atualização e exclusão do consumidor que irá adquirir os produtos disponibilizados no sistema.     |
|--------------------------------|
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RF02] O sistema deve permitir que os estabelecimentos possam manter dados de cadastro dos produtos.     |
| **Prioridade**: ( ) Desejável ( ) Essencial (x) Importante |
| [RF03] O sistema deve permitir o cadastro, atualização e exclusão do estabelecimento que ira disponibilizar os produtos no sistema.     |
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RF04] O sistema deve autorizar pagamentos dos consumidores pelo site via Pix e Cartão de Crédito.    |
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RF05] O sistema deve exibir uma listagem de estabelecimentos e produtos para o consumidor possa selecionar o produto desejado    |
| **Prioridade**: ( ) Desejável ( ) Essencial (x) Importante |
| [RF06] O sistema deve permitir que o consumidor ao selecionar um produto, possa visualizar as especificações detalhadas dos produto selecionado (descrição, quantidade, preço)      |
| **Prioridade**: (x) Desejável ( ) Essencial ( ) Importante |

## 3.3 REQUISITOS NÃO FUNCIONAIS

| [RNF 01] O sistema deve ser desenvolvido para plataformas WEB          |
|--------------------------------|
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RNF 02] O front-end do sistema deve ser desenvolvido utilizando React.js            |
| **Prioridade**: (x) Desejável ( ) Essencial ( ) Importante |
| [RNF 03] O back-end do sistema deve ser desenvolvido utilizando linguagem Java e framework Spring Boot           |
| **Prioridade**: (x) Desejável ( ) Essencial ( ) Importante |
| [RNF 04] O sistema irá conter os termos de condição de uso para estabelecimentos, conforme a legislação vigente.           |
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RNF 05] O sistema deverá utilizar como armazenamento de dados SGBD MySQL.           |
| **Prioridade**: (x) Desejável ( ) Essencial ( ) Importante |
| [RNF 06] O sistema deve apresentar cores agradáveis para a visualização do usuário.           |
| **Prioridade**: ( ) Desejável ( ) Essencial (x) Importante |
| [RNF 07] O sistema deve permitir a autenticação dos usuários por e-mail  para que possam acessar o sistema.          |
| **Prioridade**: ( ) Desejável ( ) Essencial (x) Importante |

## 3.4 REGRA DE NEGÓCIO 

| [RN 01] Obrigatório o preenchimento dos campos do produto, descrição do produto, valor unitário e imagem.  |
|--------------------------------|
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RN 02] Obrigatório preenchimento da forma de pagamento para realizar pedido. |
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |
| [RN 03] Obrigatório cadastro de usuário com nome, endereço para entrega e telefone para que possa realizar pedido. |
| **Prioridade**: ( ) Desejável (x) Essencial ( ) Importante |

