Класс "VK" представляет собой главный класс для работы с VK API.

У класса все поля **статические**, вот список полей:
- appID (идентификатор приложения)
- redirectURI (адрес переадресации)
- scope (битовая маска прав доступа приложения)
- access_token (ключ доступа пользователя)

Методы:
- showAuth(TForm $form, TChromium $browser)
- accessTokenFromURL(string $url)
- execQuery(string $method, string $params, [bool $toArray = false])
- getFriends([int $userID = null], [string $fields = "sex"], [string $order = "hints"], [string $nameCase = "nom"], [int $count = null])
- getMessages([int $out = 0], [int $count = 20])
- getDialogs([int $count = 20])
- getDialogMessages(int $peerID, [int $count = 20], [int $rev = 0])
- getUser(int $userID, [string $fields = "online,sex"], [string $nameCase = "nom"])
- sendMessage(int $peerID, string $text)