This app is primarily recommended for discreetly destroying data stored in a separate Android user profile without attracting the adversary’s attention. For this use case, the recommended setup procedure is as follows:

1. In the Setup Wizard, tap any item under **Grant necessary permissions**. Grant the app root permissions, followed by device administrator privileges and accessibility service permissions.
2. In the Setup Wizard, tap **Install the correct app version** and install the `testOnly` version of the app.
3. In the Setup Wizard, tap any item under **Set up triggers** and configure all the necessary triggers. I recommend using a combination of the password length trigger, the failed lock screen password attempts trigger, the consecutive power button presses trigger, and, if convenient for you, the USB connection trigger.
4. In the Setup Wizard, tap **Profile deletion** and open the user management settings. Create a new user, select it, and enable its deletion.
5. In the Setup Wizard, tap **Setup automatically** under **Set up antiforensic protection**.

It is also recommended to install the app in the newly created user profile, but configure it slightly differently:

1. In the Setup Wizard, tap any item under **Grant necessary permissions**. Grant the app root permissions, followed by device administrator privileges and accessibility service permissions.
2. In the Setup Wizard, tap **Install the correct app version** and install the `testOnly` version of the app.
3. In the Setup Wizard, tap any item under **Set up triggers** and configure all the necessary triggers. I recommend using a combination of the password length trigger, the failed lock screen password attempts trigger, the consecutive power button presses trigger, and, if convenient for you, the USB connection trigger.
4. In the Setup Wizard, tap **Wipe device/current user data** and enable this option in the settings.
5. In the Setup Wizard, tap **Setup automatically** under **Set up antiforensic protection**.

If you believe that you will not face any consequences if your adversary discovers that the app has deleted your data, and you are prepared to lose all your data, I recommend installing GrapheneOS and configuring its built-in duress password feature instead of using this app.

If installing GrapheneOS is not an option but you still need to wipe all data on your device, configure the app to perform a full device wipe. To do so, follow the setup procedure recommended above for the secondary user, but apply it only to the primary user.

If you do not want to grant the app root permissions, you can also try configuring secondary user profile deletion and app self-destruction using Shizuku and Dhizuku. However, keep in mind that the app is less reliable when using Shizuku and Dhizuku than when using root permissions.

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