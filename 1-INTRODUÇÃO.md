
Esta seção tem por objetivo documentar o projeto referente ao trabalho de conclusão da disciplina de Engenharia de Software do curso de Análise e Desenvolvimento de Sistemas da Faculdade Cesusc. Nas próximas seções, serão apresentados os principais problemas que motivaram a realização desse trabalho, a ferramenta de planejamento estratégico (Business Model Canvas), a visão geral da solução, e a descrição dos principais usuários da ferramenta.

## 1.1 MOTIVAÇÃO
Esta seção descreve a situação atual do negócio a ser explorado pelo projeto e o impacto que a nova solução irá prover.
Nesta seção são descritos, em linhas gerais, o cenário atual do negócio a ser impactado pela aplicação e a abordagem do projeto para este cenário, de modo a comunicar seu propósito e importância a todas as pessoas envolvidas. Deve ficar claro o motivo para que os clientes e usuários finais precisam da solução. O objetivo é motivar não apenas esses clientes/usuários como também a própria equipe de desenvolvimento. Deve-se utilizar o tempo presente para falar do problema atual e tempo futuro para falar da situação do negócio quando a nova solução for implantada. Recomenda-se utilizar uma tabela, como a descrita abaixo, para cada problema identificado.

| O problema é... |  <Descreva brevemente o problema identificado e as expectativas do cliente/usuário para sua solução.> |
|-----------------| ---------------|
| Que afeta...    | <Que stakeholders são afetados por este problema? Como?> |
| O impacto disto é... | <Que tipo de consequência prática isto ocasiona?> |
| A solução seria... | <Liste os requisitos esperados da solução a ser construída, relacionados ao problema identificado. Tecnologias específicas para a solução do problema apresentado> |

## 1.2 BUSINESS MODEL CANVAS

Esta seção apresenta o Business Model Canvas, mais conhecido como Canvas, uma ferramenta de planejamento estratégico formatada em nove blocos, que permite desenvolver, discutir e visualizar o modelo de negócio relacionado ao projeto proposto. Neste sentido, são apresentadas algumas sugestões de operação e geração de valor do negócio ao mercado, e de mapeamento de possíveis fluxos e processos. Esta ferramenta é um mapa visual pré-formatado que contém nove blocos descritos em:
1. Proposta de valor: O que sua empresa vai oferecer para o mercado que realmente terá valor para os clientes.
2. Segmento de clientes: Quais segmentos de clientes serão foco da sua empresa.
3. Os canais: Como o cliente compra e recebe seu produto e serviço.
4. Relacionamento com clientes: Como a sua empresa se relacionará com cada segmento de cliente.
5. Atividade-chave: Quais são as atividades essenciais para que seja possível entregar a proposta de valor.
6. Recursos principais: São os recursos necessários para realizar as atividades-chave.
7. Parcerias principais: São as atividades-chave realizadas de maneira terceirizada e os recursos principais adquiridos fora da empresa.
8. Fontes de receita: São as formas de obter receita por meio de propostas de valor.
9. Estrutura de custos: São os custos relevantes necessários para que a estrutura proposta possa funcionar.

<Um exemplo de Canvas, contendo os nove blocos, pode ser visualizado na imagem abaixo.>

![Business Model Canvas](https://www.gettyimages.de/detail/illustration/business-model-canvas-design-vector-lizenfreie-illustration/1226105650?adppopup=true)

### 1.3 VISÃO GERAL DA SOLUÇÃO

Esta seção apresenta de maneira detalhada as principais ideias do projeto a ser desenvolvido, destacando as principais funcionalidades que caracterizam o sistema.

<Na concepção da documentação do sistema é importante que haja uma visão geral sobre o sistema, (em alguns casos este tópico é chamado de sumário executivo) que deve ser um texto corrido sem a necessidade de nenhuma estrutura em especial. Nele deve conter a principal ideia do cliente sobre o sistema. A criação de uma visão geral deve ser feita sempre após conversar com o cliente e usuários, o analista deve ter em mente que este documento descreve as principais preocupações dos clientes. Abaixo segue o exemplo de uma visão geral de um sistema de locadora.
 - É proposto o desenvolvimento de um sistema de controle de vídeo locadora, que vai informatizar as funções de empréstimo, devolução e reserva de fitas. O objetivo de o sistema é tonar mais rápido o processo de empréstimo e garantir melhor segurança, ao mesmo tempo possibilitar melhor controle das informações por parte da gerência. Deverão ser gerados os seguintes relatórios: empréstimos por clientes, empréstimos por fitas e empréstimos por mês. O sistema deverá calcular automaticamente o valor dos pagamentos a serem efetuados em cada empréstimo, inclusive multas e descontos devidos. A impossibilidade de efetuar um pagamento deve deixar o cliente suspenso, ou seja, impossibilitando de tomar emprestadas novas fitas até saldar a dívida.>

#### 1.4 ATORES

Esta seção apresenta cada ator que desempenha um papel particular de usuário da aplicação.

< Cada ator representa um papel particular de usuário da aplicação. Porém, além de representar pessoas, os
atores também podem ser dispositivos de hardware ou até outras aplicações que devam trocar
informações com a aplicação a ser desenvolvida. > 

| Ator |  Descrição |
|-----------------| ---------------|
| < Indique o nome do ator >  | <Apresente uma breve descrição do ator. Se o ator for uma generalização de um conjunto de atores, isso deve ser indicado.> |
|              |           |
|              |           |

##### 1.5 REQUISITOS FUNCIONAIS

Esta seção apresenta as necessidades, características ou funcionalidades esperadas nos processos que são atendidos pelo software proposto.

<Em sistemas grandes é comum haver muitos casos de uso e, para facilitar a visualização deste documento,
você pode agrupá-los em subseções de casos de uso correlacionados.>

| [RF xxx ] < Nome do requisito funcional >     |
|--------------------------------|
| **Prioridade**: ( ) Desejável ( ) Essencial ( ) Importante |

Exemplos de requisitos funcionais:
 - O sistema deve permitir a geração da folha de pagamento a partir de um período especificado pelo usuário e com base no registro de produção dos operários.
 - O sistema deve gerar extrato bancário contendo nome, hora, data, saldo e movimentação.

###### 1.6 REQUISITOS NÃO FUNCIONAIS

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

| [RNF xxx ] < Nome do requisito funcional >           |
|--------------------------------|
| **Prioridade**: ( ) Desejável ( ) Essencial ( ) Importante |

<Exemplos de requisitos não funcionais:
 - Quando o sistema gerar o extrato bancário o sistema deve imprimir o extrato em até 5 segundos.
 - O sistema deve ser desenvolvido utilizando a linguagem Java.>

####### 1.7 REGRA DE NEGÓCIO 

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


