
1. Устанавливаем [расширение tampermonkey](https://chromewebstore.google.com/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo?utm_source=item-share-cb)

2. Даем все необходимые права для расширения - права разработчика
   - Обычно лежит по пути Расширения -> Tampermonkey -> Сведения -> И в правом верхнем углу
 
3. Добавляем новый скрипт

```javascript
// ==UserScript==
// @name         Skyeng easy remove pinyin
// @namespace    http://tampermonkey.net/
// @version      2026-03-01
// @description  remove pinyin
// @author       savshatrov
// @match        https://*.skyeng.ru/*
// @icon         https://storage.yandexcloud.net/student-cabinet-prod/product/favicons/skyeng/favicon.ico
// @grant        none
// ==/UserScript==

(function() {
    'use strict';
    const removeElements = () => {
        const elements = document.getElementsByTagName('ruby');
        const listOfElements = Array.from(elements);
        listOfElements.forEach(elem => {
            if (elem.children[0]?.tagName?.toLowerCase() === 'rt') {
                elem.removeChild(elem.children[0]);
            }
        });
    }

    setInterval(removeElements, 1000);
})();
```

4. Радуемся, что работает

P.S. отключить можно через значок расширения в быстром доступе
