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


 







