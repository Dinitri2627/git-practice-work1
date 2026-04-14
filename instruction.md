# Инструкция по работе с Git

## 1. Регистрация на GitHub и установка Git

### 1.1 Регистрация на GitHub
1. Перейдите на сайт [github.com](https://github.com).
2. Нажмите кнопку **Sign up**.
3. Введите email, пароль и имя пользователя.
4. Пройдите верификацию.
5. Подтвердите email по ссылке в письме.

### 1.2 Установка Git

#### Windows
Скачайте установщик с [git-scm.com](https://git-scm.com/download/win) и следуйте инструкциям.

#### macOS
`brew install git`

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install git
```

### 1.3 Первоначальная настройка
```bash
git config --global user.name "Ваше Имя"
git config --global user.email "your_email@example.com"
```

## 2. Команды для локальной работы с Git

### 2.1 Инициализация репозитория
```bash
git init
```

### 2.2 Проверка состояния
```bash
git status
```

### 2.3 Добавление файлов в индекс
```bash
git add filename.txt
git add .
```

### 2.4 Создание коммита
```bash
git commit -m "Описание изменений"
```

### 2.5 Просмотр истории
```bash
git log --oneline
```

### 2.6 Ветки
```bash
git branch new-feature      # создать
git checkout new-feature    # переключиться
git checkout -b another     # создать и переключиться
git branch                  # список
git merge new-feature       # слить в текущую
```

### 2.7 Отмена изменений
```bash
git restore file.txt        # отменить правки в файле
git restore --staged file   # убрать из индекса
git reset --soft HEAD~1     # откатить коммит, сохранив изменения
git reset --hard HEAD~1     # полная отмена коммита
```

## 3. Работа с удалённым репозиторием и форки

### 3.1 Клонирование
```bash
git clone https://github.com/user/repo.git
```

### 3.2 Связывание с удалённым репозиторием
```bash
git remote add origin https://github.com/user/repo.git
git remote -v
```

### 3.3 Отправка изменений (push)
```bash
git push -u origin main
git push
```

### 3.4 Получение изменений (pull/fetch)
```bash
git fetch origin
git pull origin main
```

### 3.5 Форки (Forks)
**Алгоритм работы:**
1. Нажать **Fork** на странице чужого репозитория.
2. Клонировать свой форк: `git clone https://github.com/ваш_логин/репозиторий.git`
3. Добавить связь с оригиналом: `git remote add upstream https://github.com/автор/репозиторий.git`
4. Создать ветку, внести изменения, запушить.
5. На GitHub создать **Pull Request**.

### 3.6 Актуализация форка
```bash
git checkout main
git pull upstream main
git push origin main
```