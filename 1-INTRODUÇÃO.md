
Esta seção tem por objetivo documentar o projeto referente ao trabalho de conclusão da disciplina de Engenharia de Software do curso de Análise e Desenvolvimento de Sistemas da Faculdade Cesusc. Nas próximas seções, serão apresentados os principais problemas que motivaram a realização desse trabalho, a ferramenta de planejamento estratégico (Business Model Canvas), a visão geral da solução, e a descrição dos principais usuários da ferramenta.

## 1.1 MOTIVAÇÃO
Esta seção descreve a situação atual do negócio a ser explorado pelo projeto e o impacto que a nova solução irá prover.

A motivação deste projeto se deu pela atenção voltada ao desperdício alimentício. 

O Índice de Desperdícios de Alimentos 2021 do Programa das Nações Unidas para o Meio Ambiente (PNUMA) mostrou, no início desde ano, a enorme escala do desperdício alimentar em todo o mundo. Em 2019, 931 milhões de toneladas de alimentos vendidos à famílias, varejistas, restaurantes e outros serviços alimentares foram desperdiçadas.

Estima-se que 17% dos alimentos disponíveis aos consumidores nos mercados, lares e restaurantes, vão diretamente para o lixo - e 60% desse lixo está em casa. Além disso os dados mostram que o desperdício alimentar no nível do consumidor é realmente u problema global, significativo em quase todos os países que o mediram.

O Brasil desperdiça cerca de 27 milhões de toneladas de alimentos por ano; 60% vêm do consumo de famílias, segundo pesquisas do Programa das Nações Unidas para o Meio Ambiente (PNUMA).

| O problema é... |  Desperdício alimentício em larga escala. A aplicação tem como foco o desperdício de alimentos pela parte dos estabelecimentos. |
|-----------------| ---------------|
| Que afeta...    | Estabelecimentos e comunidade em geral, devido ao prazo de validade e preços dos produtos. |
| O impacto disto é... | Vencimento dos produtos, e assim, seu desperdício. |
| A solução seria... | Oferta dos produtos próximos a data de validade com um percentual de desconto bastante atrativo, onde o estabelecimento possa suprir ao mínimo 50% ou 100% do valor original do produto, não saindo no prejuízo, e a população possa adquirir esses produtos a um custo muito mais baixo e acessível, evitando assim prejuízo financeiro e desperdício de alimentos. |

## 1.2 BUSINESS MODEL CANVAS

Esta seção apresenta o Business Model Canvas, mais conhecido como Canvas, uma ferramenta de planejamento estratégico formatada em nove blocos, que permite desenvolver, discutir e visualizar o modelo de negócio relacionado ao projeto proposto. Neste sentido, são apresentadas algumas sugestões de operação e geração de valor do negócio ao mercado, e de mapeamento de possíveis fluxos e processos. Esta ferramenta é um mapa visual pré-formatado que contém nove blocos descritos em:
1. Proposta de valor: Giro de estoque para estabelecimentos; fonte adicional de renda com os produtos finais de estoque dos estabelecimentos; Preços baixos para o consumidor; Visibilidade de divulgação da mercadoria.
2. Segmento de clientes: Estabelecimentos (padarias, verdureiras, mercados, etc) e consumidores de produtos alimentícios.
3. Os canais: Plataforma WEB (PratCo) e e-mail empresarial.
4. Relacionamento com clientes: Self-service (feedback do sistema) e suporte ao cliente.
5. Atividade-chave: Funcionamento da loja/plataforma com os produtos disponíveis para vender e comprar.
6. Recursos principais: Grande base de usuários e estabelecimentos.
7. Parcerias principais: Equipe de marketing e provedores de pagamentos.
8. Fontes de receita: Sem receita.
9. Estrutura de custos: Marketing e Desenvolvimento da plataforma.

![Business Model Canvas](https://www.canva.com/design/DAFR4lS5pUk/QSwxsvqiyLLzE7FqzINboA/view?utm_content=DAFR4lS5pUk&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## 1.3 VISÃO GERAL DA SOLUÇÃO

Esta seção apresenta de maneira detalhada as principais ideias do projeto a ser desenvolvido, destacando as principais funcionalidades que caracterizam o sistema.

 - É proposto o desenvolvimento de um sistema de delivery, onde os estabelecimentos possa disponibilizar os produtos com data próxima a validade com um percentual de desconto onde possa ser de 40% à 70% de desconto em cima do valor bruto do produto, podendo suprir o gasto com o produto para que não tenha esse prejuízo financeiro, e a população possa adquirí-los antes que venham a vencer, afim de que possa ser um valor acessível para uma maior comercialização dos mesmos. O objetivo do sistema é a comercialização destes produtos por um valor muito mais abaixo do costumado, afim de evitar desperdícios. O sistema dará a possibilidade do comerciante disponibilizar os produtos, com suas respectivas informações, preço de varejo e preço com desconto, assim como permitirá ao estabelecimento informar quantas unidades estão disponíveis para venda.

## 1.4 ATORES

Esta seção apresenta cada ator que desempenha um papel particular de usuário da aplicação.

< Cada ator representa um papel particular de usuário da aplicação. Porém, além de representar pessoas, os
atores também podem ser dispositivos de hardware ou até outras aplicações que devam trocar
informações com a aplicação a ser desenvolvida. > 

| Ator |  Descrição |
|-----------------| ---------------|
| Administrador | Além de administrar o correto funcionamento do sistema e informações disponibilizadas nele. |
| Estabelecimentos | Responsável pela disponibilização dos produtos na plataforma online.|
| Clientes/Usuários | Responsável pela compra dos produtos disponíveis na plataforma.|

## 1.5 REQUISITOS FUNCIONAIS

Esta seção apresenta as necessidades, características ou funcionalidades esperadas nos processos que são atendidos pelo software proposto.

Como o sistema ainda está em desenvolvimento, é apresentado apenas alguns dos requisitos funcionais do mesmo.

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

## 1.6 REQUISITOS NÃO FUNCIONAIS

Nesta seção, estão especificados os requisitos não funcionais ou atributos de qualidade que não estão diretamente relacionados à funcionalidade de um sistema.

<Alguns exemplos de categorias de RNFs seguem abaixo:
<OBS: anexar imagem da árvore de categoria dos requisitos não funcionais>
 - Confiabilidade: RNFs associados à frequência e severidade de falhas da aplicação e habilidade de recuperação delas.
 - Desempenho: RNFs associados à eficiência, uso de recursos e tempo de resposta da aplicação.
 - Documentação: RNFs associados à documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades etc.
 - Implantação: RNFs associados ao modo como será implantada a solução.
 - Implementação: RNFs associados a padrões obrigatórios; linguagens de programação; limites de recursos; ambientes operacionais; sistemas de gerenciamento de banco de dados etc.
 - Interfaces com Sistemas Externos: RNFs associados às restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação etc.
 - Interfaces com Usuário: RNFs associados à interface com o usuário, considerando as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação etc.
 - Interfaces de Comunicação: RNFs associados a qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos etc.
 - Interfaces de Hardware: RNFs associados a alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado etc.
 - Legal: RNFs associados às restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir.
 - Licenciamento: RNFs associados às condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir.
 - Padrões: RNFs associados a padrões ou normas que devem ser seguidos pela aplicação ou pelo seu processo de desenvolvimento.
 - Performance: RNFs associados ao comportamento do produto ou sistema em situações de estresse ou adversas.
 - Segurança: RNFs associados à integridade, privacidade e autenticidade dos dados da aplicação.
 - Suportabilidade: RNFs associados à manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade.
 - Usabilidade: RNFs associados à facilidade de uso da aplicação.

<Cada RNF deve ser especificado em uma subseção própria, como indicado abaixo. Descreva o RNF,
assinale sua prioridade.>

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

## 1.7 REGRA DE NEGÓCIO 

Esta seção apresenta as regras de negócio, que são declarações que definem ou restringem algum aspecto
do negócio e que podem ser implementadas por um sistema computacional.

<As RNs são definidas através de uma declaração independente que especifica a execução de uma ou mais
ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do
sistema e fazem parte de um ou mais casos de uso.>

| [RN xxx ] < Nome regra de negócio>         |
|--------------------------------|
| **Prioridade**: ( ) Desejável ( ) Essencial ( ) Importante |

Exemplos de regras de negócio:
 - Reduzir para um dia o tempo de geração da folha de pagamento de salários.
 - Quando o sistema gerar o extrato bancário o sistema deve apresentar a movimentação dos 5 último dias.


