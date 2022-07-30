### Principal diferença do container e de uma MV: 
```
MV tem seu sistema operacional, mas precisa instalar outros para rodar a aplicação
Container tem um único sistema operacional e cada aplicação roda como um processo em cima de um container.
```

### Container: 
```
Processo isolado que é executado através de um runtime
Ele é enganado pensando que é uma máquina, mas ele é um processo que empresta o kernel do sistema operacional "Pai"
```
### Problemas:
```

Container caiu, o que fazer?
E se precisar escalar?
Qual o IP do cantainer?
loadbalance
TLS/SSL
Comunicação
Segurança
Sistema ficou lento
Controle de acesso...

KUBERNETES VEIO PARA RESOLVER ESSES PROBLEMAS.
```

### Kubernetes: Orquestrador de containers
```
Container roda no Kubernetes
Pod: envolve um ou mais containers. Ele tem um IP, consegue definir recurso computational. 
```

<b>Fonte: Fullcycle</b>

![image](https://user-images.githubusercontent.com/52608531/175287495-3763d271-d609-4884-a1d4-b09a3b869a42.png)
