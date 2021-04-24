### Описание
Поведение ракеты можно представить в виде последовательности состояний, которые сменяют друг друга при определенных условиях. Для реализации такой модели поведения системы был создан абстрактный класс `BlipState`, с помощью которого реализуется [паттерн "Состояние"](https://refactoring.guru/ru/design-patterns/state)

### Поля:
* `static BlipEmptyState* emptyState` - статический экземпляр _пустого состояния_
* `BlipState* nextState` - состояние, сменяющее текущее
* `String* id` - идентификатор состояния

### Методы и конструкторы BlipState:
* `BlipState(BlipSystem* pBlipSystem, String id)`
* `BlipState(BlipSystem* pBlipSystem, String id, BlipState* nextState)`
* `virtual void init() = 0` - инициализатор состояния. Вызывается каждый раз при смене состояния системы
* `virtual void execute() = 0` - метод исполнения логики состояния. Вызывается каждый раз в методе `BlipSystem::execute()`, если данное состояние - ведущее
* `void next()` - смена текущего состояния на `nextState`