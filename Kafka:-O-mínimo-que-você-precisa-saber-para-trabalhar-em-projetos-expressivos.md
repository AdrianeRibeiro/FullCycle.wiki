- Plataforma para trabalhar com dados - recebe e possibilita que outros sistemas leiam esses dados.
- Nasceu no linkedin.
- Rápida para se trabalhar com dados em tempo real.
- Tudo orientado a eventos, que são produzidos a todo momento. 
- Usado para que sistema possam conversar.
- Não é só um sistema de mensageria. 
- Armazena todos os eventos. Período de retenção é configurado.
- Trabalha de forma escalável.

***

- Producer: Sistema que Produz o evento/a mensagem. Exemplo: fiz uma compra. Essa mensagem vai para o kafka, onde fica gravada no broker.
- Kakfa: é dividido em brokers. Ele é um cluster, uma junção de várias máquinas. Cada máquina é chamada de broker. 
- Consumer: lê as mensagens gravadas no kafka.
- Zookeeper: Gerencia o cluster.
- Tópico: As mensagens/dados (informações) é enviado para um tópico. Um tópico é divido em partições. Quando eu crio um tópico, é possível falar quantas partições ele vai ter. As partições aumentam a segurança dos dados. O tópico trabalha como um log.

> PRODUCER FAZ A MENSAGEM, KAFKA GUARDA E O CONSUMER LÊ.
