### Definições:
```
- gRPC: framework desenvolvido pela google. Tem o objetivo de facilitar o processo de comunicação entre sistemas de forma rápida, leve, independente de linguagem.
- Quando utilizar: Microsserviços, Backend, Mobile, via Browsers (não é comum).
- RPC: Remote Procedure Call.
- Protocol Buffers: linguagem da google, serializa dados. Mensagens são pequenas, sendo serealizadas mais rápidas.
- Uma forma de juntar Protocol Buffers e HTTP
```

### Protocol Buffers vs JSON: 
```
Arquivos binários < JSON
Processo de serialização é mais leve (CPU) do que JSON
Gasta menos recurso de rede
Processo é mais veloz
```

### HTTP/2
```
Dados trafegados são binários e não texto como no HTTP 1.1
Utiliza a mesma conexão TCP para enviar e receber dados do cliente e do servidor (Multiplex)
Server Push
Headers são comprimidos
MUITO MAIS RÁPIDO QUE O HTTP 1.1
```

