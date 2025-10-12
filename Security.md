OIDC и Vault поднимаются при помощи докера: ``docker-compose up -d``. Входить можно по ui через *admin:admin* (в keycloak). 
### Vault
#### Инициализация
Я создал отдельно скрытый репозиторий для хранения, экспорта и импорта секретов. Всё до жути автоматизировано баш-скриптами. Всё, что нужно на старте - запустить compose-файл. С первого раза может не запуститься, поэтому просто рестартни контейнер. В логах увидишь примерно следующее:
<img width="869" height="273" alt="image" src="https://github.com/user-attachments/assets/23b66122-a74a-416d-90ad-001eec278098" />


Тебе из всего этого нужен `token`. Копируешь его, идёшь в `configserver` основного проекта и создаёшь *.env* файл (в папке ресурсов, на одном уровне с `bootstrap`), куда помещаешь строку  `VAULT_TOKEN=значениетвоеготокена`. 
#### Создание новых секретов
Вход в ui (http://localhost:8200/ui/vault/) осуществляется также через токен. Когда зайдёшь увидишь движок `kv`, в котором уже есть пара секретов для auth-сервиса. 
**ВАЖНО:** path должен соответствовать с названием сервиса! Условно если у тебя прописано `spring.application.name=service-name`, то и конкретный секрет должен лежать в *kv/service-name*:

<img width="636" height="198" alt="image" src="https://github.com/user-attachments/assets/53b1b3c6-5784-46d2-9c22-f803be2f56a1" />


Вроде элементарная херня, но я на этом очень погорел, когда не понимал, почему плейсхолдеры не работают корректно, а в логах пусто. 
#### Экспорт и импорт
Для этих целей есть пара скриптов в папке */scripts*. Создал новый секрет -> запустил *export.sh* -> Бинго! 
Если в проекте появлись какие-то изменения уже с моей стороны, то после подтягивания изменений запускаешь *import.sh*.
### Keycloak
Тебе надо будет создать клиент и тестового пользователя:
1. **Realm Settings**: Tokens → Access Token Lifespan: 5 мин, Refresh Token: 30 мин.
2. **Clients** → create client:
<img width="867" height="335" alt="image" src="https://github.com/user-attachments/assets/7d2b3a13-161e-4b09-beed-3f5e6fd35840" />
<img width="862" height="447" alt="image" src="https://github.com/user-attachments/assets/e232d2ab-90dc-4a92-9783-24cc3d92d7ab" />
<img width="899" height="421" alt="image" src="https://github.com/user-attachments/assets/be133f5f-d9cf-4d9c-b5bd-3118cbc9dd90" />

4. **Users** → Add user:
    - Username: user, Email: [user@example.com](mailto:user@example.com).
    - Credentials: Password "user" (Temporary OFF).
    - Role Mappings: Assign "admin" (создай в Realm Roles, если нет).
Не помню, что там с реалмом, но я вроде оставил дефолтный master. 
- Проверка: curl http://localhost:8085/realms/master/.well-known/openid-configuration — вернёт JSON с endpoints (token_endpoint и т.д.).
- Если 404: то вероятно realm не создан
Вообще можешь чё-угодно создавать, я вроде бы всё сделал так, что в конфигах отсуствует хардкод (за исключением реалма). 

Базовые настройки безопасности уже сделаны: они лежат в основном для всех `application.prop` и `auth-service.prop`. Когда ты будешь создавать новые сервисы, либо там где-то ограничивать доступ к api, то ты всё делаешь сугубо в своём `SecurityConfig`. 
**Как проверить ограничение:**
1. Делаешь post-запрос к http://localhost:8072/authservice/auth/login с телом:

```
{
  "username": "<your_created_user.username>",
  "password": "your_created_user.password"
}
```

В ответе получишь токены. Если получаешь ошибку 415, надо добавить заголовок *Content-Type* со значением *application/json*. Если недавно стартовал сервис и ты получаешь 401, то надо немного подождать (возможно в этот момент он где-то регистрируется) и повторить снова. 
2. Копируешь *access_token*, лезешь в *Authorization* -> *Bearer token* и вставляешь туда. Затем твой запрос к защищённому api: http://localhost:8081/private