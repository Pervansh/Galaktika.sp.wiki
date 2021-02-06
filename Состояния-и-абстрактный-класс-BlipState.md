### Описание
Поведение ракеты можно представить в виде последовательности состояний, которые сменяют друг друга при определенных условиях. Для реализации такой модели поведения системы был создан абстрактный класс `BlipState`, с помощью которого реализуется [паттерн "Состояние"](https://refactoring.guru/ru/design-patterns/state)

## Методы и конструкторы BlipState
* `BlipState(BlipSystem* pBlipSystem, String id);`
* `virtual void init() = 0;`
* `virtual void execute() = 0;`
* `void next();`