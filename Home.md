### Ferramentas de mensageria

- estabelece a comunicação entre aplicações e serviços.
- comunicação assíncrona, quando não se espera uma resposta na hora. Exemplo, relatório com 10.000 registros.
- traz resiliência, mesmo que o sistema esteja fora do ar. Mensagem vai para o broker.
- Exemplo de uso: faço uma compra, processa cartão de crédito, nota fiscal, chama transportadora.

***
### Conceitos por trás da Arquitetura Baseada a eventos (EDA)

- Microserviços: viabiliza a sub-divisão do domínio. Favorece independência e escabilidade.
- Escabilidade: não é fazer deploys independentes.
- No microsserviço, evitar fazer tudo de forma síncrona. Isso pode sobrecarregar a rede.
- Resiliência: se adaptar, sem quebrar. Gerar uma indisponibilidade, só em uma parte do sistema. Partir do princípio que algo ruim vai acontecer em algum momento, por isso tenha uma plano B. Pode aumentar o custo.
