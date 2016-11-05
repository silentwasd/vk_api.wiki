Класс "VK" представляет собой главный класс для работы с VK API.

#У класса все поля **статические**, вот список полей:
- appID (идентификатор приложения)
- redirectURI (адрес переадресации)
- scope (битовая маска прав доступа приложения)
- access_token (ключ доступа пользователя)

#Методы:
- showAuth(TForm $form, TChromium $browser)
- accessTokenFromURL(string $url)
- execQuery(string $method, string $params, [bool $toArray = false])
- getFriends([int $userID = null], [string $fields = "sex"], [string $order = "hints"], [string $nameCase = "nom"], [int $count = null])
- getMessages([int $out = 0], [int $count = 20])
- getDialogs([int $count = 20])
- getDialogMessages(int $peerID, [int $count = 20], [int $rev = 0])
- getUser(int $userID, [string $fields = "online,sex"], [string $nameCase = "nom"])
- sendMessage(int $peerID, string $text)

#Подробный осмотр
##showAuth(TForm $form, TChromium $browser)
Показывает _$form_ форму и загружает URL авторизации в _$browser_ браузер.  
Например: `VK::showAuth(c("Form1"), c("Form1->chromium1"));`
- $form - объект класса _TForm_, форма в DevelStudio
- $browser - объект класса _TChromium_, компонент "Chromium"

##accessTokenFromURL(string $url)
Парсит из _$url_ строки ключ доступа пользователя (_access_token_).  
Например: `VK::accessTokenFromURL("https://oauth.vk.com/blank.html#access_token=123");` (результат: 123)
- $url - строка, адрес из которого нужно взять _access_token_

##execQuery(string $method, string $params, [bool $toArray = false])
Выполняет запрос _$method_ методу с _$params_ параметрами. Может вывести результат в виде _ассоциативного массива_.  
Например: `VK::execQuery("users.get", "user_ids=123,456,789")` (результат: _ответ на запрос_)  
- $method - строка, название метода, к которому нужно обратиться
- $params - строка, параметры метода
- $toArray - bool, если true, то результат функции - _ассоциативный массив_