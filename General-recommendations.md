Regardless of your usage scenario, I recommend following these guidelines:
* Use all triggers (duress password, USB connection, brute force, and buttons). Data destruction will start when one of these triggers is activated. Each trigger protects against different types of attacks.
* Disable any methods of unlocking the device other than the password.
* If you don't have root rights, it's better to set up the app to trigger on the volume buttons. Otherwise, you can set up the app to trigger on either the power button or the volume buttons.
* It is recommended that you either erase all data on the device or delete the user profile. Files cannot be deleted until the device is unlocked for the first time. If the trigger is activated before unlocking the device for the first time, file deletion will begin after unlocking. Other actions, such as self-destruction of the application, can then be started. Therefore, deleting files is only recommended if you cannot or do not want to grant special permissions to the application. It is better to keep your secret files in a separate profile and delete it!
* If you set up the app to delete data in the specified user profile, use the "Disable multiuser UI" setting to automatically disable the user switching UI. Otherwise, an adversary may use the pull-down settings menu to access a list of your users from the lock screen.
* Stop unused profiles using the "Profiles" menu.
* If you set up this app to delete data in the specified user profile, install the app in that profile and set it up to wipe data on all triggers.
* Make sure the app is working properly, and that data deletion and app uninstallation don't take too long. You can use logs to run tests. Test before use! Test again after updating the app. If something goes wrong, create an issue on GitHub and attach the logs.

## RU
Независимо от сценариев использования, я рекомендую следовать следующим рекомендациям:

* Активируйте все триггеры (ввод пароля, USB-соединение, брутфорс, нажатия на кнопки). Уничтожение данных начнется при активации одного из этих триггеров. Каждый из них защищает вас от разных типов атак.
* Отключите все методы разблокировки устройства, кроме разблокировки по паролю.
* Если у вас нет root-прав, то лучше настроить удаление данных при нажатии на кнопки громкости, а не на кнопку питания.
* Рекомендуется или стирать все данные на устройстве, или удалять пользовательский профиль. Удаление файлов невозможно до первой разблокировки устройства. В случае активации триггера до первой разблокировки устройства удаление файлов начнётся только после разблокировки, и только после этого могут быть запущены другие действия, такие как самоуничтожение приложения. Поэтому удаление файлов рекомендуется только если вы не хотите или не можете выдать приложению особые разрешения. Лучше храните свои секретные файлы в отдельном профиле и удаляйте его!
* Отключите безопасный режим загрузки или сделайте это приложение системным, если можете. Безопасный режим загрузки может быть использован для обхода защиты, предлагаемой этим приложением. Впрочем, отключение безопасного режима загрузки может вызвать подозрения.
* Если вы настроили это приложение на удаление данных в определённом пользовательском профиле, настройте автоматическое отключение интерфейса для переключения между пользователями с помощью опции "Disable multiuser UI automatically". В противном случае злоумышленник может воспользоваться выпадающим меню настроек, чтобы получить список ваших пользователей на экране блокировки.
* Останавливайте пользователей, работающих в фоне, в меню "profiles"
* Настройте автоматическую перезагрузку устройства, чтобы оно переходило в более защищённое состояние BFU.
* Если вы настроили это приложение для удаления данных в указанном профиле пользователя, установите это приложение и в этом профиле пользователя и настройте приложение на удаление всех данных при срабатывании всех триггеров.
* Убедитесь, что приложение работает и удаление данных с деинсталляцией приложения не занимают много времени. Вы можете использовать логи для проведения тестирования. Проверьте работу приложения перед использованием! Проверяйте работу приложения после обновлений! Если что-то не так, пожалуйста, создайте проблему на GitHub и покажите логи.