Regardless of your use case, I recommend following these guidelines:

* Install the testOnly version of the application. You can find the [installation instructions](https://github.com/bakad3v/Android-AntiForensic-Tools#installation) in the README.
* Application is working unreliably with Shizuku and Dhizuku. Please grant app root rights, admin rights and accessibility service rights if you want it to work more predictable.
* Instead of the duress password trigger, it's better to setup a password length trigger. With password length trigger, you would be able to hide password characters on lock screen from other accessibility services and peeping.
* Enable all triggers (password length, USB connection, brute force, and button presses). Data destruction will begin as soon as any one of these triggers is activated. Each protects you from different types of attacks.
* Disable all unlocking methods except password-based unlocking. PIN-codes are not supported yet.
* If you don’t have root rights, it is better to configure data deletion via the volume buttons rather than the power button.
* It is recommended either to wipe all data on the device/current user profile or to delete the user profile. File deletion is not possible before the first device unlock. If a trigger activates before the first unlock, file deletion will only begin after the device is unlocked, and only then can other actions (such as app self-destruction) be performed. Therefore, file deletion is recommended only if you don’t want to or cannot grant the app special permissions. It is better to keep your sensitive files in a separate profile and delete that profile!
* If you configure full device wipe, don’t forget to disable safe mode. If you configure profile deletion, enable app self-destruction, TRIM, and hiding of the multiuser UI; also disable logging and safe mode.
* If you use Shizuku for app self-destruction, enable app hiding as well, in case self-destruction fails.
* If you configure this app to delete data in a specific user profile, install the app in that profile too and set it to delete all profile data when any trigger activates (only the profile’s data will be deleted).
* If that's possible, reboot your phone when data is destroyed. It will remove some traces of data destruction from your device's memory.
* If you use Magisk for managing root permissions, open Magisk settings -> Superuser -> Superuser notification and select "none". Toasts from Magisk may reveal the usage of this app to adversary.
* Remove any traces of Android AntiForensic Tools apk file and GitHub page from your device and browser.
* Make sure the app works properly and that data deletion together with app uninstallation does not take too long. You can use logs for testing. Test the app before using it! Test the app again after updates! If something is wrong, please open an issue on GitHub and provide the logs.

The app includes a Setup Wizard to help you follow these recommendations.

## RU
Независимо от сценариев использования, я рекомендую следовать следующим рекомендациям:

* Установите testOnly версию приложения. [Инструкция](https://github.com/bakad3v/Android-AntiForensic-Tools/blob/master/README_RU.md#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0) по установке приведена в README. 
* Приложение работает нестабильно с Dhizuku и Shizuku. Рекомендуется дать приложению root-права, права администратора и права accessibility-сервиса для корректной работы.
* Вместо триггера на конкретный пароль лучше настройте триггер на длину пароля - тогда вы сможете скрывать введённые символы на экране блокировки и их не смогут подсмотреть другие accessibility-сервисы или противник.
* Активируйте все триггеры (триггер на длину пароля, USB-соединение, брутфорс, нажатия на кнопки). Уничтожение данных начнется при активации одного из этих триггеров. Каждый из них защищает вас от разных типов атак.
* Отключите все методы разблокировки устройства, кроме разблокировки по паролю. Приложение пока что не распознаёт пин-коды, на экране блокировки должен быть установлен именно пароль!
* Если у вас нет root-прав, то лучше настроить удаление данных при нажатии на кнопки громкости, а не на кнопку питания.
* Рекомендуется или стирать все данные на устройстве/в пользователе, или удалять пользовательский профиль. Удаление файлов невозможно до первой разблокировки устройства. В случае активации триггера до первой разблокировки устройства удаление файлов начнётся только после разблокировки, и только после этого могут быть запущены другие действия, такие как самоуничтожение приложения. Поэтому удаление файлов рекомендуется только если вы не хотите или не можете выдать приложению особые разрешения. Лучше храните свои секретные файлы в отдельном профиле и удаляйте его!
* Если вы настроили полное уничтожение данных на устройстве, не забудьте отключить безопасный режим. Если вы настроили уничтожение профиля, активируйте самоуничтожение приложения, TRIM и скрытие multiuser UI, отключите логи и безопасный режим. 
* Если для самоуничтожения приложения вы используете Shizuku, то тогда активируйте и скрытие приложения на случай, если самоуничтожение не сработает.
* Если вы настроили это приложение для удаления данных в указанном профиле пользователя, установите это приложение и в этом профиле пользователя и настройте приложение на удаление всех данных профиля при срабатывании любого триггера.
* Если у вас будет возможность, перезагрузите устройство после уничтожения данных - после перезагрузки из системы исчезнут некоторые остаточные данные.
* Если вы используете Magisk, откройте настройки -> Superuser -> Superuser notification и выберите "none" - уведомления от Magisk могут раскрыть противнику факт использования приложения.
* Удалите apk-файл приложения с вашего устройства, а страницу github приложения из вашего браузера.
* Убедитесь, что приложение работает и удаление данных с деинсталляцией приложения не занимают много времени. Вы можете использовать встроенные логи для проведения тестирования. Проверьте работу приложения перед использованием! Проверяйте работу приложения после обновлений! Если что-то не так, пожалуйста, создайте проблему на GitHub и покажите логи.

В приложении есть Setup Wizard, который поможет вам следовать этим рекомендациям. 