DDD
Muito mais do que somente dividir a aplicação por camadas.
É uma abordagem de modelagem de software com foco na complexidade da aplicação.

Facilitar a implementação de regras/processos através do conhecimento do domínio.
**Design Guiado pelo Conhecimento do domínio** 

Quando devo implementar o DDD?
Se tiver conhecimento suficiente sobre DDD você irá saber, na dúvida não implemente.
Verificar tabela de pontos de complexidade : https://www.eduardopires.net.br/2016/08/ddd-nao-e-arquitetura-em-camadas/

### DDD - Ideia lançada no livro Domain-Driven Design do Eric Evans, 2003
Indicado para aplicações complexas, com muitas entidade e regras de negócio  
Pontos chave:  
Ubiquituos Language  
Bounded Context  
Context Map  

### Passos para implementação

1 - Discussão de linguagem Ubíqua - Domain Experts + Devs  
2 - Modelagem Estratégicas: Capturar Grandes elementos da aplicação e distribuir entre dominios principais, auxiliares e genéricos. *Modulos da aplicação  
3 - Mapa de contexto: Definido os contextos é necessário definir as ligações entre eles  
4 - Definir a arquitetura dos contextos  
5 - Modelagem Tática - Definir as agregações das entidades e escrever as classes  

Linguagem Ubíqua
- Vocabulário de **todos **os temos específicos do domínio.
- Compartilhado por todos no projeto para evitar desentendimentos
- Usadas em todas formas faladas e escritas de comunicação.
- Extremamente necessária para definição do mapa de contexto e definição da modelagem estratégica.
- Pessoas usam linguagens diferentes
- Terminologias em comum
- Ajudando os requisitos do usuário fazerem mais sentido

### ## Papéis dentro de um projeto
Domain Expert - "Product Owner"
- Conhece do negócio, os processos e seus termos
- Define novos termos, processos e regras
- Tem conhecimento da operação

Time de desenvolvimento
- Precisa do apoio do Domain Expert para entender o processo, e as terminologias do negócio.

### Linguagem Ubíqua - como extrair e definir
- Através de reuniões e brainstorm
- Linguagem natural, não artificial
- Composta e refinada com o tempo
- Fluente e única : Atende ao Domain Expert e a Equipe Técnica
  
Ubiqua: Usada em todo lugar  
- User Stories e Requisitos Funcionais
- Reuniões
- E-mails
- Documentação técnica
- Documentação do cliente
- O cliente conhece e usa
- Os departamentos relacionados usam
- **O código fonte usa**

**Descobrir **a linguagem ubiqua  
**Compreender **o domínio do negócio
**Desenvolver **o modelo
 
### Dicas Linguagem Ubíqua
- Criar uma documentação da linguagem Ubíqua em uma wiki
- Contratar / Escalar especialistas
- Evitar siglas
- Definir idioma
- Evitar misturar idiomas, com exceção a termos técnicos como Repository. Trocar métodos GetClienteById por ObterClientePorId.
- Sincronizar com código fonte

### Onde usar linguagem Ubiqua
- Muitas definições difíceis de entender
- O negócio é novo e está crescendo
- O domínio será descoberto conforme o tempo
- A linguagem ubíqua pode mudar, mas não indefinidamente, pois a mudança implica em várias sincronizações de código e documentação

## Context Map
### Bounded Context
- Contexto delimitado onde um elemento tem um significado bem definido, usando a linguagem ubíqua
- Além dos limites do context a linguagem muda, cada contexto delimitado tem sua própria linguagem ubíqua
- Domínio dividido em uma teia de contextos interconectados, cada contexto delimitado tem sua arquitetura e implementação.

### Porque dividir em vários contextos
- Remover ambiguidade e duplicação
- Simplificar o design dos módulos
- Integração dos componentes externos

**## Dominios e Contextos**
**Bounded Context**
- Cada contexto possui sua linguagem ubiqua
- Arquitetura independente
- Interface de Serviços

### Como definir os contextos delimitados
 - Conversa com Domain expert para entender a aplicação
 - Identificar elementos da linguagem ubíqua com as anotações da conversa com o Domain Expert
 - Identificar as possíveis ações
 - Extrair os contextos

### Modelo de negócio vs Modelo de Domínio
Identificar a entidade comum entre as áreas, esse será o modelo de negócio.
A entidade comum no modelo de negócio aparecerá em todos os contextos, porém somente com as propriedades importantes para o contexto
A entidade é dividida em várias entidades porém pode ser persistida como uma única entidade no banco de dados.
Pode ser também divido em vários bancos de dados por contexto, eles são identificados por ID 
Resumo: A entidade é quebrada em pedaços de acordo com seu significado no contexto.

## Integridade do modelo em risco
Características que indicam que a integridade do modelo está em risco:  
- O mesmo termo possui significado diferente entre times ou contexto
- O mesmo termo representa elementos diferentes
- Dependência com sistemas externos
- Dependência com código legado
- Áreas funcionais da aplicação são melhor tratadas separadamente
- Entidades compartilhadas entre times e contextos correm alto risco de virar uma bola de lama ("Big Ball of Mud").

A aplicação é um resultado de uma composição de múltiplos contextos.
O número de contextos delimitados refletem a organização física da empresa (Conway's Law).


## Tipos de relacionamento entre contextos
**Contexto fornecedor:** Fornece dados e informações  - Pode haver negociação nas mudanças - Upstream
**Contexto cliente:** Consome dados do fornecedor - Pode haver negociação nas mudanças - Downstream
**Contexto parceiro:** Pode consumir e forneceer dados, alterações nos parceiros influenciam os outros parceiros - Múto
**Contexto conformista: (Geralmente contextos externos)** - Nenhuma negociação é permitida. Qualquer alteração no upstream pode quebrar sua aplicação sem aviso prévio, para isso é necessário uma camada anti-corrupção (Camada de tradução das entidades da aplicação para o contexto externo).
**Direção do Relacionamento: **Contextos **Upstream** influenciam contextos Downstream. Essas influências afetam: binários, mudanças, cronograma.  
É algo como supply chain, caso mude algo no contexto Upstream, o contexto Downstream precisa ser alterado.


![](https://snipboard.io/PvXsU6.jpg)


               

## Definindo um estilo arquitetural
 - Entendimento do negocio
UX, UseCases, Business, PErsistência.  
Pattern  
Persistência Híbrida    

### Patterns
- Transaction Script Pattern
Cada ação do usuário executa uma ação, essa ação é trabalhada e persistida atráves de uma transação lógica (Apresentação e dados)

- Table Module Pattern
Um módulo por tabela no banco de dados

- Domain Model Pattern
Aggregate Objects - Entidade que possui diversas entidades agregadas.  
Persistência Agnóstica - Applicação não sabe como é persistido os dados    
Alinhada com os serviços de domínio

- Onion Architecture
Arquitetura Cebola - Clean Architecture
Define um núcleo (Domain), que só pode ser acessado se passar por outras camadas.  
Ex:  
Infra -  Serviços auxiliares da aplicação como Cache, Segurança e etc. / UserInterface - Interface do usuário
Application Services - Serviços relacionados a aplicação, não diretamente a logica de negócios
Domain Services - Serviço de acesso aos métodos do domínio
Domain - Dominio e camada de negocios
As dependências vão sempre de cima pra baixo.

- Arquitetura Hexagonal (Ports and Adapters)
![](https://snipboard.io/MWvafm.jpg)


## Camadas sugeridas para DDD
Presentation - Front
Business Layer 
 Application - Recebe e retorna informações trabalhadas para o front. Orquestra ações disparadas pelos elementos de apresentação.
 Domain - Regras de negócio (Entidades e Processos) - Domain modal Pattern, Servicos de Dominio(Processos)
Infrastructure - Persistencia, Segurança, Logging e Tracing, Inversion od Control, Caching, Networks
 Isolar os detalhes de implementação.


## Modelagem Tática (Como modelar as entidades)
- Mapear o contexto é fundamental
- Modelar os objetos de dominio conforme identificados na UL
- Database Agnostic
- Modelo deve ser fácil de persistir
- Persistir não deve ser a única preocupação
- A principal preocupação deve ser manter o sentido com o processo de negócio do domínio
- Linguagem Ubíqua
- Entender a linguagem para entender o negócio
- Manter a linguagem do negócio alinhada com o código


#Serviços de dominio  
Onde ficam as ações dos requisitos permitidos e aprovadas pelos domain experts
  
#Repositório
Apenas uma classe que persiste entidades e agregações.
Trata meio de acesso ao banco e gerenciamento de connection strings
  
#Eventos de dominio
Oferecem resiliencia efetiva para expressar comportamentos do mundo real

#Servicos de Dominio
Possuem responsabilidades de negocios que não são possiveis colocar na entidade, por exemplo quandoé utilizado um repositorio
Persistencia é feita atraves de interfaces de repositório
É uma ação do usuário definida na linguagem obíqua, deve ser reconhecido e aprovado pelo DomainExpert

#Eventos de dominio
Notificações feitas pelos services quando algo acontece e é preciso executar alguma funcionalidade fora da responsabilidade do dominio, como envio de email por exemplo. Ver MediaTR

