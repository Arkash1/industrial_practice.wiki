# Руководство пользователя QR Code Generator

**QR Code Generator** — это мобильное приложение для быстрого создания и сканирования QR-кодов.
С его помощью вы можете генерировать коды для подключения к Wi-Fi, обмена ссылками и контактами, а также сохранять важную информацию в историю.

## Главный экран
На главном экране отображаются доступные типы QR-кодов, которые вы можете создать.

*   Выберите нужную иконку (Текст, Сайт, Wi-Fi и др.), чтобы начать процесс создания.
*   Нижняя панель навигации позволяет переключаться между режимами: "Создать", "Сканер" и "История".
*   Приложение запоминает последнюю активную вкладку для вашего удобства.

<img width="300" height="600" alt="HomeFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/HomeFragment.png" />


## Создание QR-кода
В разделе создания вы вводите данные, которые хотите зашифровать.

1.  Заполните необходимые поля (например, вставьте ссылку или введите название сети Wi-Fi и пароль).
2.  Нажмите на иконку палитры, чтобы настроить цвет кода и фона под ваш стиль.
3.  Нажмите кнопку "Сгенерировать", чтобы получить готовый QR-код.
4.  Приложение автоматически проверит введенные данные перед созданием.

<img width="300" height="600" alt="CreateQrFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/CreateQrFragment.png" />
<img width="300" height="600" alt="CreateQrFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/qrmake.png" />

<img width="300" height="600" alt="CreateQrFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/qrmake2.png" />
<img width="300" height="600" alt="CreateQrFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/qrmake3.png" />


## Сканер кодов
Для считывания информации перейдите на вкладку "Сканер":

*   Наведите камеру устройства на QR-код.
*   Сканирование происходит автоматически и мгновенно.
*   Кнопка с иконкой молнии позволяет включить фонарик в условиях плохой освещенности.
*   После успешного сканирования вы сразу увидите результат на экране.

<img width="300" height="600" alt="ScannerFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/ScannerFragment.png" />
<img width="300" height="600" alt="ScannerFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/sou2.png" />

## Результат и действия
После генерации или сканирования открывается экран результата.

*   Вы видите крупное изображение кода и расшифрованный текст.
*   Кнопка "Сохранить" загружает изображение QR-кода в галерею вашего телефона.
*   Кнопка "Поделиться" позволяет отправить изображение через мессенджеры или соцсети.
*   Нажмите на иконку звезды, чтобы добавить этот код в "Избранное" для быстрого доступа.

<img width="300" height="600" alt="CreateQrFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/qrmake3.png" />
<img width="300" height="600" alt="CreateQrFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/share.png" />

## История операций
Раздел "История" хранит все ваши действия:

*   Здесь отображаются как созданные вами коды, так и отсканированные ранее.
*   С помощью фильтра "Избранное" можно отобразить только самые важные записи.
*   Нажмите на любую запись, чтобы снова открыть её и показать код.
*   Смахните запись влево, чтобы удалить её из истории.

<img width="300" height="600" alt="HistoryFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/HistoryFragment.png" />
<img width="300" height="600" alt="HistoryFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/fav.png" />
<img width="300" height="600" alt="HistoryFragment" src="https://github.com/Arkash1/industrial_practice/blob/master/docs/delete.png" />