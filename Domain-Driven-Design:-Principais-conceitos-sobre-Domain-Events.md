> Use um evento de domínio para capturar uma ocorrência de algo que aconteceu no domínio.
- **Domínio da aplicação:** regras de negócios, o coração da aplicação.

> A essência de um evento de domínio é que você o usa para capturar coisas que podem desencadear uma mudança no estado do aplicativo que você está desenvolvendo. Esses objetos de evento são processados para causar alterações no sistema e armazenados para fornecer um AuditLog. Exemplo: change address.

- Todo evento deve ser representado em uma ação realizada no passado: 

```
Ação                         Evento
------------------------------------------
Criar Usuário                UserCreated
E-mail enviado               EmailSent

```
- **Quando usar:** 
```
normalmente um Domain Event deve ser utilizado quando queremos notificar outros Bounded Contexts (pode ser dentro da mesma aplicação, ou fora dela - microsserviços) de uma mudança de estado. 
```

- **Componentes:** 
```
- Event: representa o que aconteceu. Geralmente, contém Data/Hora e dados.
- Handler: executa o processamento quando um evento é chamado.
- Event Dispatcher: responsável por armazenar e executar os handlers de um evento quando ele for chamado.
```

- **Dinâmica:** 
```
- Criar um event dispatcher
- Criar um evento
- Criar um handler para o evento
- Registrar o Evento, juntamente com o Handler no "Event Dispatcher"

Para disparar um evento, basta executar o método "notify" do "Event Dispatcher". Nesse momento, todos os handlers registrados no evento serão executados.
```

