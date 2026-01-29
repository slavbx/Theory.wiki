Записи - это неизменяемые объекты Plain Old Java Objects (POJO).
```
java
record Room(String name, String description, List<String> exits) {
}
```
Записи - это отличный способ определить небольшие неизменяемые объекты
без необходимости создавать отдельный POJO с большим количеством объемного
шаблонного кода.