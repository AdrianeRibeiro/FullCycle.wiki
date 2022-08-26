- DDD é algo muito mais abrangente do que Clean Arch.
- Ao trabalhar com patters do DDD, é possível utilizá-los no Clean Arch.

### Elementos do DDD

- Domínio: coração da aplicação
    - Entidade
    - Agregados
    - Value Objects

- Camadas de Domínio, Serviços de Domínio, Aplicação

<br>

### Elementos do Clean Arch
- Entidades
- UseCases
- Gateways
- External Interfaces

<br>

### No DDD:

- _Entidade = Identidade_
> Algo único que possui um id. Armazena  estado e trabalha com comportamento.


- _Entidades anêmicas_
> Não possuem regras de negócio ou comportamento e apenas armazenam estado. Não é recomendado utilizá-las com DDD.

- _Entidades ricas_
> Possuem comportamentos baseado nas regras de negócio da aplicação.

- _Entidade 1 <-> Entidade 2_
> Para eu conseguir trabalhar com uma regra de negócio, preciso utilizar mais de uma entidade.
> Domain Service: utiliza 2 ou mais entidades para criar as regras de negócio da aplicação.