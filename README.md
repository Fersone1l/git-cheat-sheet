# Шпрагалка для Git

---

## **Настойка Git**

```
git config --global user.name "Ваше Имя"
git config --global user.email "ваша@почта.com"
git config --list              #Проверить настройки
```

## **Просмотр информации**

```
git status                          # Текущее состояние
git log                             # История коммитов
git diff                            # Изменения в файлах
git remote -v                       # Список удалённых репозиториев
```

## **Рабочий процесс (базовый)**

```
git add имя_файла                   # Добавить файл в staging
git add .                           # Добавить ВСЕ файлы
git commit -m "Описание изменений"  # Создать коммит
git push origin main                # Отправить на GitHub
```

## **Синхронизация с GitHub**

```
git pull                            # Скачать изменения
git push                            # Отправить изменения
```

### **Типичный рабочий день:**

```git pull                         # 1. Скачать свежие изменения
# ... работаем над кодом ...
git add .                           # 2. Добавляем изменения
git commit -m "feat: new feature"   # 3. Коммитим
git push                            # 4. Отправляем на GitHub
```


