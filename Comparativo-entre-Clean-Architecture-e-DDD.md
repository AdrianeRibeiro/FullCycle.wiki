- DDD é algo muito mais abrangente do que Clean Arch.
- Ao trabalhar com patters do DDD, é possível utilizá-los no Clean Arch.

### Elementos do DDD

- Domínio: coração da aplicação
    - Entidade
    - Agregados
    - Value Objects

- Camadas de Domínio, Serviços de Domínio, Aplicação

### Elementos do Clean Arch
- Entidades
- UseCases
- Gateways
- External Interfaces

### Entidade No DDD

- _Entidade = Identidade_
> Algo único que possui um id. Armazena  estado e trabalha com comportamento.


- _Entidades anêmicas_
> Não possuem regras de negócio ou comportamento e apenas armazenam estado. Não é recomendado utilizá-las com DDD.

- _Entidades ricas_
> Possuem comportamentos baseado nas regras de negócio da aplicação.

- _Entidade 1 <-> Entidade 2_
> Para eu conseguir trabalhar com uma regra de negócio, preciso utilizar mais de uma entidade.
> Domain Service: utiliza 2 ou mais entidades para criar as regras de negócio da aplicação.


### Application Service no DDD: 
- Camada de Aplicação. Orquestra um fluxo.
```
Exemplo:
Intancia uma entidade com dados que estão chegando, chama um repositório e salva os dados. 
Envia um email e dispara um evento. 
Não estou focado na regra e sim no fluxo da aplicação.
```

### Entidade No Clean Arch

- Consolida regras de negócio
> Uncle Bob não diz o que utilizar para implementar

```
Entidade no DDD -> Enterprise Business Rule
Domain Service no DDD -> Enterprise Business Rule
Entidade na Clean Arch = Entidades no DDD + Domain Service
```

