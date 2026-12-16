# Подробные примеры конфигов TACACS+ с группами и подключением к AD через техучётку

Отдельный каталог с детально расписанными примерами:

- `tac_plus-ng-ad-groups.cfg` — для tac_plus-ng (Marc Huber). Группы, профили, ruleset, MAVIS/LDAP к AD с сервисной учёткой.
- `tac_plus-classic-ad.cfg` — для классического tac_plus (с MAVIS). Группы, сервисы, подключение к AD через техучётку.

В AD создай группы с CN: ADMIN, OPERATOR, READONLY (или с префиксом, если используешь AD_GROUP_PREFIX).

Техучётка: svc_tacacs@company.local с правами на чтение пользователей и групп (минимум).

Пароли и ключи — плейсхолдеры, замени на реальные. Не коммить боевые пароли.

Проверка:
- tac_plus-ng -P файл.cfg
- mavistest -d -1 файл.cfg tac_plus-ng username password
