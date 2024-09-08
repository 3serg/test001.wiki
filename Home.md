Welcome to the my test wiki!

Напоминалка)))
Создаем ветку:
              git branch имя_ветки
git branch task001
              git checkout имя_ветки
git checkout task001

git status  -проверка что закоммичено - показывает незакоммиченные файлы

git add .
git commit -m "Сообщение коммита"
git push origin имя_ветки  ---заливаем ветку в репозиторий.

Объединение моей ветки с основной
git checkout main         ---переходим в основную ветку
git pull origin main        ---актуализируем осн. ветку
git merge task1   ---сшиваем рабочую ветку task1 с основной
если конфликты, ошибки исправляется вручную в текстовом редакторе
git add .
git commit -m 'Слияние с веткой task001'
git push origin main ---отправьте обновлённую основную ветку в удалённый репозиторий
