- DDD é algo muito mais abrangente do que Clean Arch.
- Ao trabalhar com patters do DDD, é possível utilizá-los no Clean Arch.

> Elementos do DDD

- Domínio: coração da aplicação
    - Entidade
    - Agregados
    - Value Objects

- Camadas de Domínio, Serviços de Domínio, Aplicação

<br>

> Elementos do Clean Arch
- Entidades
- UseCases
- Gateways
- External Interfaces

<br>

> No DDD:

- **Entidade = Identidade** - algo único que possui um id. Armazena  estado e trabalha com comportamento.

- **Entidades anêmicas**: não possuem regras de negócio ou comportamento e apenas armazenam estado. Não é recomendado utilizá-las com DDD.

- **Entidades ricas**: possuem comportamentos baseado nas regras de negócio da aplicação.

- **Entidade 1 <-> Entidade 2**. Para eu conseguir trabalhar com uma regra de negócio, preciso utilizar mais de uma entidade.
    - Domain Service: utiliza 2 ou mais entidades para criar as regras de negócio da aplicação.