# Organization examples

These examples show related organization rules in context. The names and
operations are illustrative; adapt them to the code being written.

## Class attributes, properties, and visibility groups

Class attributes precede methods and are separated by visibility. Instance
attributes are grouped inside the constructor. The property and its setter stay
together among the instance methods.

```python
class MessageBuffer:
    default_capacity = 100

    _minimum_capacity = 1

    def __init__(self, name: str, *, capacity: int) -> None:
        self.name = name
        self.capacity = capacity

        self._messages: list[str] = []

    @property
    def capacity(self) -> int:
        return self._capacity

    @capacity.setter
    def capacity(self, value: int) -> None:
        if value < self._minimum_capacity:
            msg = "Capacity must be positive"
            raise ValueError(msg) from None

        self._capacity = value

    def add(self, message: str) -> None:
        if len(self._messages) >= self.capacity:
            msg = "Buffer is full"
            raise ValueError(msg) from None

        self._messages.append(message)
```

The main object can be positional; an additional setting is passed by name:

```python
buffer = MessageBuffer("notifications", capacity=MessageBuffer.default_capacity)
buffer.add("New message")
```

## Method groups

Place instance methods before class methods and static methods. Other special
methods follow ordinary methods at the bottom of the class.

```python
from typing import Self


class Temperature:
    def __init__(self, celsius: float) -> None:
        self.celsius = celsius

    def display(self) -> str:
        return f"{self.celsius:.1f} °C"

    @classmethod
    def from_fahrenheit(cls, degrees: float) -> Self:
        celsius = cls._to_celsius(degrees)

        return cls(celsius)

    @staticmethod
    def _to_celsius(fahrenheit: float) -> float:
        return (fahrenheit - 32) * 5 / 9

    def __str__(self) -> str:
        return self.display()
```
