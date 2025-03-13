# SignalR
**SignalR** — это библиотека для реализации веб-приложений реального времени. Она упрощает двустороннюю коммуникацию между сервером и клиентами, позволяя серверу мгновенно отправлять данные клиентам без ожидания их запросов. 

SignalR автоматически выбирает оптимальный способ связи:
* WebSockets (наиболее эффективный, поддерживается современными браузерами).
* Server-Sent Events (SSE).
* Long Polling (для старых браузеров).

## Хабы
Хаб — это высокоуровневый канал связи, который позволяет клиенту и серверу вызывать методы друг друга.

![image1](https://github.com/user-attachments/assets/50c56edb-f89d-49b3-99cd-9d371cfaea26)

## Серверная часть

```csharp
// Базовый класс для хаба SignalR.
public abstract class Hub : IDisposable
{
    protected Hub();

    // Получает или задает объект, который может использоваться для вызова методов на клиентах, подключенных
    // к этому концентратору.
    public IHubCallerClients Clients { get; set; }

    // Получает или задает контекст вызывающего концентратора.
    public HubCallerContext Context { get; set; }

    // Получает или задает менеджера группы.
    public IGroupManager Groups { get; set; }

    public void Dispose();

    // Вызывается при установке нового соединения с концентратором.
    public virtual Task OnConnectedAsync();
   
    // Вызывается при разрыве соединения с концентратором.
    public virtual Task OnDisconnectedAsync(Exception? exception);
    
    // Освобождает все ресурсы, используемые в данный момент этим экземпляром Microsoft.AspNetCore.SignalR.Hub
    //
    // Параметры:
    // disposing:
    // true, если этот метод вызывается методом Microsoft.AspNetCore.SignalR.Hub.Dispose, в противном случае false.
    protected virtual void Dispose(bool disposing);
}
```

### Клиенты

`Clients` — это свойство серверного хаба, которое позволяет отправлять сообщения клиентам или группам клиентов. 
Оно предоставляет гибкие методы для таргетированной рассылки данных, чтобы сервер мог управлять тем, какие клиенты получат 
сообщение.
Основные возможности:
1. Отправка сообщений конкретным клиентам
- По `ConnectionId`.
- По идентификатору пользователя (`UserIdentifier`).
- Всем клиентам, кроме указанных.
2. Работа с группами
- Отправка сообщений всем участникам группы. 
- Рассылка внутри группы, исключая определенных клиентов.
3. Динамическое управление аудиторией - комбинирование методов (например, отправка всем в группе, кроме отправителя).  

Свойства и методы `Clients`:
Метод/Свойство | Описание
-- | --
Clients.All | Отправка сообщения всем подключенным клиентам.
Clients.Caller | Отправка клиенту, который вызвал текущий метод на сервере.
Clients.Others | Отправка всем клиентам, кроме текущего (кто вызвал метод).
Clients.Client(connectionId) | Отправка конкретному клиенту по его ConnectionId.
Clients.User(userId) | Отправка всем подключениям пользователя с указанным идентификатором.
Clients.Group(groupName) | Отправка всем клиентам в группе groupName.
Clients.OthersInGroup(group) | Отправка всем в группе, кроме текущего клиента.
Clients.AllExcept(ids) | Отправка всем, кроме клиентов с указанными ConnectionId.


### Контекст хаба 

Контекст хаба — это «паспорт» клиентского подключения. 
Он дает доступ к данным о клиенте, его аутентификации и позволяет управлять его взаимодействием с сервером. 
Доступен внутри методов хаба через свойство Context.

Основные свойства контекста:

1. `Context.ConnectionId` - Уникальный идентификатор подключения клиента. Используется для прямой отправки сообщений конкретному клиенту:

```csharp
await Clients.Client(Context.ConnectionId).SendAsync("ReceiveMessage", "Сообщение только вам!");
```

2. `Context.UserIdentifier` - Идентификатор пользователя (логин или ID), задается через аутентификацию (например, JWT или Cookie).

```csharp
// Отправка сообщения текущему пользователю
await Clients.User(Context.UserIdentifier).SendAsync(...);
```
3. `Context.User` - Объект с данными аутентифицированного пользователя (если используется аутентификация ASP.NET Core).

```csharp
var userId = Context.User.FindFirstValue(ClaimTypes.NameIdentifier);
```

4. `Context.Items` - Коллекция для хранения данных в рамках текущего подключения (как HttpContext.Items).
```csharp
Context.Items["LastActivity"] = DateTime.UtcNow;
```
5. `Context.Features` - Низкоуровневые функции подключения (например, доступ к HTTP-заголовкам при использовании WebSockets).
```csharp
    var httpContext = Context.GetHttpContext();
```

### Группы
Группы — это механизм для объединения клиентов в логические группы, чтобы упростить массовую рассылку сообщений определенным участникам. 
Они подходят для случаев, где нужно отправлять данные не всем клиентам, а только выбранной аудитории (например, участникам конкретного чата).

Как работают группы:
- Группа автоматически создается при добавлении первого клиента и удаляется, когда все клиенты покидают ее.
- Имя группы — это произвольная строка (например, "chat_123", "support_room").
- Клиенты добавляются в группу на сервере через метод `Groups.AddToGroupAsync`.
- Удаляются через `Groups.RemoveFromGroupAsync`.
- Сообщения отправляются всем участникам группы через `Clients.Group("groupName")`.


### Пример реализации хаба

Клиенты подключаются к серверным хабам SignalR через специальный URL, который указывает на конкретный хаб.
```csharp
// Program.cs
builder.Services.AddSignalR();
var app = builder.Build();

app.UseEndpoints(endpoints => 
{
    endpoints.MapHub<ChatHub>("/hubs/chat"); // URL для хаба ChatHub
});
```

```csharp
public class ChatHub : Hub
{
    // Метод, вызываемый клиентом
    public async Task SendMessage(string user, string message)
    {
        // Отправить сообщение всем клиентам
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}
```
В данном случае метод SendMessage говорит всем клиентам выполнить метод ReceiveMessage с параметрами user и message. 
"ReceiveMessage" — это имя метода, который должен быть реализован на стороне клиента. 

***

## Клиентская часть(TO DO)

Клиент должен подключиться к серверному хабу:
```javascript
// index.ts
const connection = new signalR.HubConnectionBuilder()
    .withUrl("http://ваш-сервер/hubs/chat")
    .build();
```

Метод клиента, который вызывает сервер:
```javascript
// Клиент подписывается на метод "ReceiveMessage"
connection.on("ReceiveMessage", (user, message) => {
    console.log(`${user}: ${message}`);
    const chatDiv = document.getElementById("chat");
    chatDiv.innerHTML += `<div>${user}: ${message}</div>`;
});
```

Вызов метода из хаба сервера на клиенте:
```javascript
// Вызов серверного метода "SendMessage" с аргументами
connection.invoke("SendMessage", "user123", "Привет!")
    .then(() => console.log("Сообщение отправлено!"))
    .catch(err => console.error("Ошибка:", err));
```