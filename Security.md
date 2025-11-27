OIDC и Vault поднимаются при помощи докера: ``docker-compose up -d``. Входить можно по ui через *admin:admin* (в keycloak). 
# Vault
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
Если в проекте появлись какие-то изменения уже с моей стороны, то запускаешь *import.sh*.
# Keycloak
## 1. Клиент для фронта
- Иди в **Clients** → **Create client**
- **Client ID:** `front-client`
- **Client authentication:** выключи
- **Valid redirect URIs:** `http://localhost:3000/*`
- **Web origins:** `*`

![front-client](https://github.com/user-attachments/assets/4773bbb3-e613-4d2c-8404-abc9b841d5f4)

---

## 2. Клиент для бека
- **Clients** → **Create client**
- **Client ID:** `backend-client`
- **Client authentication:** включи
- **Service accounts roles:** включи
- **Valid redirect URIs:** `http://localhost:80/*`
- **Web origins:** `*`

### Права для Service Account:
- Открой вкладку **Service Account Roles**
- Выставь права:
  - `manage-users`
  - `view-users`
  - `query-groups` 
  - `query-users`

![service-account](https://github.com/user-attachments/assets/c2b4a40c-5e1c-4f23-80a5-38cd161ff673)

---

## 3. Настройка Vault
- Иди в **Vault**
- Создай путь `user-service`
- Запиши туда:
  - **client_id:** `backend-client`
  - **client_secret:** [возьми из настроек backend-client]

![vault](https://github.com/user-attachments/assets/a57f75ce-119c-4954-bad1-8c34cf81fee8)

---

## 4. Создай тестовых юзеров
- **Users** → **Create user**
- Создай трех пользователей:
  - Покупатель (логин: `customer`)
  - Продавец (логин: `seller`)
  - Админ (логин: `admin`)
- Задай им пароли

---

## 5. Создай роли
- **Realm roles** → **Create role**
- Создай роли:
  - `USER`
  - `SELLER`
  - `ADMIN`

---

## 6. Назначь роли юзерам
- Вернись в **Users**
- Открой каждого юзера → вкладка **Role Mapping**
- Назначь соответствующие роли


По реалму я всё делал в мастере (это конечно плохо, но не сильно актуально). 
- Проверка: curl http://localhost:8074/realms/master/.well-known/openid-configuration — вернёт JSON с endpoints (token_endpoint и т.д.).
- Если 404: то вероятно realm не создан
Вообще можешь чё-угодно создавать, я вроде бы всё сделал так, что в конфигах отсуствует хардкод (за исключением реалма). 

<del>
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
</del>