Once you have set up triggers, you can choose what actions your app will perform.
* Run TRIM. After deleting data, a TRIM operation will be run, which will mark the blocks with deleted data as free. May make it difficult to recover deleted data, **recommended, especially if you are deleting files**. Requires root.
* Wipe data. Factory reset the device if called from the primary user, otherwise deletes user data. Any superuser (admin, dhizuku, or root) will work, but if you have Android 14 or later and want to do factory reset, then dhizuku or root permissions are required. Remember that deleting all data will be obvious to the adversary.
* Remove itself. After deleting the data, the app will delete itself. Rooting or dhizuku permissions is required, however, when used with dhizuku rights, Android devices will likely show a notification that the app has been uninstalled, making it obvious to the enemy. **It is strongly recommended to enable and use with root.**
* Clear itself. The app will clear its data and permissions after finishing deleting your data. A less secure alternative to self-destruct for use with dhizuku privileges. If used with dhizuku privileges, it is incompatible with admin privileges. Requires dhizuku or root privileges, Android 9 and above.
* Clear data. The app will clear its data after finishing deleting your data. Does not require permissions. After calling this function, the app can hide itself if the corresponding option is selected.
* Hide itself. The app will hide itself after finishing deleting all data. Another less secure alternative to self-destruct for use with dhizuku privileges. **If this option is called with dhizuku privileges, the app will be hidden only from the launcher, but it will be visible in the settings!**. If used with dhizuku privileges, it is incompatible with admin privileges. Requires dhizuku or root privileges.

You can also destroy data by clicking "Destroy data" text.

## RU
После настройки триггеров вы можете выбрать, какие действия будет выполнять ваше приложение.

* Run TRIM. После удаления данных будет запущена операция TRIM, которая пометит блоки с удалёнными данными, как свободные. Может затруднить восстановление удалённых данных, рекомендуется, особенно если вы удаляете файлы. Требуется root.
* Wipe data. Стирает все данные, если вызвана с основного пользователя, иначе удаляет данные пользователя. Подойдёт любой суперпользователь (админ, dhizuku или root), но если у вас Android 14 и больше и вы хотите стереть все данные, то требуются права dhizuku или root-права. Помните, что удаление всех данных будет очевидно для противника.
* Remove itself. После удаления данных приложение удалит себя. Требуются root-права или права dhizuku, однако при использовании с правами dhizuku устройства Android, скорее всего, покажет уведомление об удалении приложения, сделав это очевидным для противника. Настоятельно рекомендуется включить и использовать с root-правами.
* Clear itself. Приложение очистит свои данные и разрешения после завершения удаления ваших данных. Менее надёжная альтернатива самоуничтожению для использования с правами dhizuku. Если используется с правами dhizuku, то несовместимо с правами администратора. Требуются права dhizuku или root, Android 9 и выше.
* Clear data. Приложение очистит свои данные после завершения удаления ваших данных. Не требует разрешений. После вызова этой функции приложение может скрыть себя, если выбрана соответствующая опция.
* Hide itself. Приложение скроет себя после завершения удаления всех данных. Ещё одна менее надёжная альтернатива самоуничтожению для использования с правами dhizuku. Если эта опция будет вызвана с правами dhizuku, то приложение будет скрыто только из лаунчера, но оно будет видно в настройках!. Если используется с правами dhizuku, то несовместимо с правами администратора. Требуются права dhizuku или root.

Вы также можете запустить уничтожение данных, нажав на текст "Destroy data".