1. Точка с запятой
2. 2 пробела
3. Строки в ' ' и если есть интерполяция то ``
4. Строки длиннее 80 символов нужно разделять, выполняя перенос через конкатенацию строк.
5. Используйте === и !== вместо == и !=.
6. Проверка на `undefined` в условиях 
`if (collection && collection.length) { //some code }`
7. Если `if (collection && collection.length)` то 
`if (collection && collection.length) { return false; }`
7. Если `if (collection)` то 
`if (collection) return false;`
9. Не используем запятую в конце массива и объекта
10. Сохраняем связаные с компонентом настройки в обьекте компонента по примеру https://github.com/SentryGear/Kwake/pull/10/files - цвет