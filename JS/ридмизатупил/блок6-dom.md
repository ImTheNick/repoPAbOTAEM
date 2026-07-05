# Блок 6: DOM (Document Object Model)

## 📋 Список выполненных задач

| № | Название задачи | Статус |
|---|-----------------|--------|
| 6-1 | Изменение текста | ✅ |
| 6-2 | Изменение стилей через класс | ✅ |
| 6-3 | Создание элементов списка | ✅ |
| 6-4 | Удаление элементов | ✅ |
| 6-5 | Генерация каталога | ✅ |
| 6-6 | Модальное окно | ✅ |
| 6-7 | Таблица через DOM | ✅ |

---

## 🔍 Описание задач и решений

### Задача 6-1: Изменение текста

**Цель:** Научиться изменять содержимое элементов на странице.

**Методы поиска элементов:**
```javascript
// По ID
const element = document.getElementById('elementId');

// По CSS-селектору (один элемент)
const element = document.querySelector('#elementId');

// По CSS-селектору (все элементы)
const elements = document.querySelectorAll('.className');
```

**Изменение содержимого:**
```javascript
const textElement = document.querySelector('#text');
const button = document.querySelector('#changeBtn');

button.addEventListener('click', function() {
    textElement.textContent = 'Новый текст';
});
```

**Важное различие:**
- `.textContent` — устанавливает только текст (безопасно)
- `.innerHTML` — может содержать HTML-разметку (требует осторожности)

---

### Задача 6-2: Изменение стилей через класс

**Цель:** Управлять внешним видом элементов через CSS-классы.

**Методы работы с классами:**
```javascript
const element = document.querySelector('.card');

// Добавить класс
element.classList.add('active');

// Удалить класс
element.classList.remove('active');

// Переключить класс
element.classList.toggle('active');

// Проверить наличие класса
if (element.classList.contains('active')) {
    // класс присутствует
}
```

**Реализация переключателя:**
```javascript
button.addEventListener('click', function() {
    card.classList.toggle('active');
});
```

**Преимущества подхода:**
- Разделение оформления (CSS) и логики (JavaScript)
- Возможность применения сложных стилей одним действием
- Лёгкость поддержки и изменения дизайна

**Не рекомендуется:**
```javascript
// Плохая практика — inline-стили через JS
element.style.color = 'red';
element.style.backgroundColor = 'blue';
element.style.padding = '10px';
```

---

### Задача 6-3: Создание элементов списка

**Цель:** Программное создание и добавление элементов в DOM.

**Процесс создания элемента:**
```javascript
// 1. Создание элемента
const li = document.createElement('li');

// 2. Заполнение содержимым
li.textContent = 'Текст элемента';

// 3. Добавление атрибутов/классов (опционально)
li.className = 'list-item';

// 4. Добавление в DOM
list.appendChild(li);
```

**Полная реализация:**
```javascript
const input = document.getElementById('taskInput');
const button = document.getElementById('addBtn');
const list = document.getElementById('taskList');

button.addEventListener('click', function() {
    const text = input.value.trim();
    
    if (text === '') {
        return; // Не добавляем пустые элементы
    }
    
    const li = document.createElement('li');
    li.textContent = text;
    list.appendChild(li);
    
    input.value = ''; // Очистка поля ввода
});
```

---

### Задача 6-4: Удаление элементов

**Цель:** Реализовать возможность удаления элементов из DOM.

**Метод удаления:**
```javascript
element.remove(); // Удаляет сам элемент
```

**Реализация списка задач с удалением:**
```javascript
function createTaskElement(text) {
    const li = document.createElement('li');
    li.className = 'task-item';
    
    const span = document.createElement('span');
    span.textContent = text;
    
    const deleteBtn = document.createElement('button');
    deleteBtn.textContent = 'Удалить';
    deleteBtn.className = 'delete-btn';
    
    deleteBtn.addEventListener('click', function() {
        li.remove(); // Удаляем весь элемент списка
    });
    
    li.appendChild(span);
    li.appendChild(deleteBtn);
    
    return li;
}
```

**Важные моменты:**
- Обработчик удаления привязывается к кнопке
- Удаляется родительский элемент (`li`), а не сама кнопка
- Обработчик работает для всех динамически созданных элементов

---

### Задача 6-5: Генерация каталога

**Цель:** Полностью построить каталог товаров из данных через JavaScript.

**Архитектура:**
```javascript
const products = [
    { id: 1, title: 'Товар 1', price: 1000 },
    { id: 2, title: 'Товар 2', price: 2000 }
];

function renderCatalog() {
    const container = document.getElementById('catalogContainer');
    
    // Очистка контейнера
    container.innerHTML = '';
    
    // Создание карточек
    products.forEach(function(product) {
        const card = createProductCard(product);
        container.appendChild(card);
    });
}

function createProductCard(product) {
    const card = document.createElement('div');
    card.className = 'product-card';
    
    const title = document.createElement('h3');
    title.textContent = product.title;
    
    const price = document.createElement('p');
    price.textContent = `${product.price} ₽`;
    
    card.appendChild(title);
    card.appendChild(price);
    
    return card;
}
```

**Ключевые принципы:**
- Очистка перед отрисовкой предотвращает дублирование
- Отдельная функция для создания карточки (повторное использование)
- Данные и представление разделены

---

### Задача 6-6: Модальное окно

**Цель:** Реализовать модальное окно с несколькими способами закрытия.

**HTML-структура:**
```html
<button id="openBtn">Открыть</button>

<div class="modal" id="modal">
    <div class="modal-overlay" id="overlay"></div>
    <div class="modal-content">
        <button class="close-btn" id="closeBtn">×</button>
        <h2>Модальное окно</h2>
        <p>Содержимое...</p>
    </div>
</div>
```

**CSS (показ/скрытие):**
```css
.modal {
    display: none;
}

.modal.show {
    display: flex;
}
```

**JavaScript:**
```javascript
const modal = document.getElementById('modal');
const openBtn = document.getElementById('openBtn');
const closeBtn = document.getElementById('closeBtn');
const overlay = document.getElementById('overlay');

// Открытие
openBtn.addEventListener('click', function() {
    modal.classList.add('show');
});

// Закрытие по кнопке
closeBtn.addEventListener('click', function() {
    modal.classList.remove('show');
});

// Закрытие по overlay
overlay.addEventListener('click', function() {
    modal.classList.remove('show');
});
```

**Преимущества подхода:**
- Управление видимостью через CSS-класс
- Несколько способов закрытия улучшают UX
- Простота реализации анимаций через CSS transitions

---

### Задача 6-7: Таблица через DOM

**Цель:** Создать таблицу с данными пользователей программно.

**Структура данных:**
```javascript
const users = [
    { id: 1, name: 'Анна', email: 'anna@example.com', role: 'admin' },
    { id: 2, name: 'Иван', email: 'ivan@example.com', role: 'user' }
];
```

**Генерация таблицы:**
```javascript
function renderTable(users) {
    const tbody = document.querySelector('#userTable tbody');
    
    // Очистка
    tbody.innerHTML = '';
    
    // Создание строк
    users.forEach(function(user) {
        const tr = document.createElement('tr');
        
        // Ячейка с именем
        const tdName = document.createElement('td');
        tdName.textContent = user.name;
        tr.appendChild(tdName);
        
        // Ячейка с email
        const tdEmail = document.createElement('td');
        tdEmail.textContent = user.email;
        tr.appendChild(tdEmail);
        
        // Ячейка с ролью
        const tdRole = document.createElement('td');
        tdRole.textContent = user.role;
        tr.appendChild(tdRole);
        
        tbody.appendChild(tr);
    });
}
```

---

## 📚 Полученные знания

### Методы работы с DOM

| Категория | Метод | Назначение |
|-----------|-------|-----------|
| **Поиск** | `getElementById()` | Поиск по ID |
| | `querySelector()` | Поиск по CSS-селектору (первый) |
| | `querySelectorAll()` | Поиск по CSS-селектору (все) |
| **Создание** | `createElement()` | Создание элемента |
| **Добавление** | `appendChild()` | Добавление в конец |
| | `append()` | Добавление (несколько элементов) |
| | `prepend()` | Добавление в начало |
| **Удаление** | `remove()` | Удаление элемента |
| **Содержимое** | `textContent` | Текстовое содержимое |
| | `innerHTML` | HTML-содержимое |
| **Классы** | `classList.add()` | Добавить класс |
| | `classList.remove()` | Удалить класс |
| | `classList.toggle()` | Переключить класс |

### Лучшие практики

**1. Разделение concerns:**
- HTML — структура
- CSS — оформление
- JavaScript — поведение

**2. Использование классов вместо inline-стилей:**
```javascript
// ✅ Хорошо
element.classList.add('active');

// ❌ Плохо
element.style.color = 'red';
```

**3. Очистка перед отрисовкой:**
```javascript
container.innerHTML = ''; // Предотвращает дублирование
```

**4. Валидация данных:**
```javascript
if (input.value.trim() === '') {
    return; // Не обрабатываем пустой ввод
}
```

---

## ✅ Выводы

Работа с DOM — фундаментальный навык frontend-разработки:

1. **querySelector/querySelectorAll** — универсальные методы поиска элементов
2. **classList** — правильный способ управления стилями
3. **createElement + appendChild** — создание динамического контента
4. **textContent vs innerHTML** — выбор зависит от типа содержимого
5. **Разделение логики** — данные, отрисовка и обработка событий должны быть разделены

Понимание DOM критично для:
- Создания интерактивных интерфейсов
- Работы с динамическим контентом
- Понимания работы современных фреймворков

Все современные библиотеки и фреймворки (React, Vue, Angular) работают с DOM, но абстрагируют низкоуровневые операции. Знание нативного DOM API помогает понимать, что происходит "под капотом".
