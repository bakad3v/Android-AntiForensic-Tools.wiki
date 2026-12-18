Depending on which threat model you consider more realistic, I recommend different app settings:

* If you believe the risks associated with rooting the device are not worth it, or you think you won’t face consequences if an adversary discovers the app wiped your data, do not grant the app root rights. Configure the app to wipe all device data and disable safe mode. You can also configure removal of the secondary user profile and self-destruction via Shizuku, but remember that self-destruction via Shizuku is less reliable than self-destruction using root.

* If, however, you are concerned that obvious data deletion or traces of the app on the device would cause you problems, grant the app root rights. In that case, I recommend configuring removal of the secondary user profile and self-destruction using root.

## RU
Это приложение рекомендуется использовать прежде всего для того, чтобы незаметно для глаз противника уничтожить данные в отдельном пользователе. В таком случае рекомендованная последовательность действий при настройке приложения выглядит так:
1. В setup wizard кликните на любой пункт в списке Grant necessary permissions. Дайте приложению рут-права, затем права администратора и accessibility сервиса
2. В setup wizard нажмите на пункт "Install the correct app version". Установите testOnly версию приложения.
3. В setup wizard нажмите на любой пункт меню "Set up triggers" и настройте все нужные триггеры. Рекомендую набор из триггера на длину пароля, на число неправильный паролей на экране блокировки, на число кликов по кнопке включения подряд, и, если вам это удобно, триггер на usb подключение.
4.  В setup wizard нажмите "Profile deletion" и перейдите в настройки пользователей. Создайте нового пользователя, выберите его и активируйте его удаление.
5. В setup wizard нажмите setup automatically под пунктом Set up antiforensic protection.

В того пользователя, которого вы создали, тоже рекомендуется поставить приложение, но настроить его несколько по-другому:

1. В setup wizard кликните на любой пункт в списке Grant necessary permissions. Дайте приложению рут-права, затем права администратора и accessibility сервиса
2. В setup wizard нажмите на пункт "Install the correct app version". Установите testOnly версию приложения
3. В setup wizard нажмите на любой пункт меню "Set up triggers" и настройте все нужные триггеры. Рекомендую набор из триггера на длину пароля, на число неправильный паролей на экране блокировки, на число кликов по кнопке включения подряд, и, если вам это удобно, триггер на usb подключение.
4. В setup wizard нажмите на пункт Wipe device/current user data и активируйте этот пункт в настройках. 
5. В setup wizard нажмите setup automatically под пунктом Set up antiforensic protection.

Если вы думаете, что вам не грозят последствия, если ваш противник обнаружит, что приложение удалило ваши данные, и вы готовы к уничтожению всех ваших данных, то вместо этого приложения я рекомендую поставить Graphene OS и настроить пароль под принуждением в этой ОС. Если возможности поставить Graphene OS нет, но вам все равно нужно полное уничтожение данных на устройстве, то настройте приложение на удаление всех данных устройства - для этого воспроизводите все настройки, рекомендованные выше для отдельного пользователя, но только в основном пользователе.

Если вы не хотите предоставлять приложению рут-права, вы также можете попробовать настроить удаление профиля вторичного пользователя и самоуничтожение с помощью Shizuku и Dhizuku, но помните, что приложение работает с Shizuku и Dhizuku менее надёжно, чем с root правами.