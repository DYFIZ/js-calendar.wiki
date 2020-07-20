***
String.prototype.capitalize

```javascript
let capitalize = str => str.replace(/^./gi,str[0].toUpperCase());
```

***
 Напишите функцию camelize(str), которая преобразует строки вида «my-short-string» в «myShortString».

```javascript
let camalize=(str)=>{
    let words=str.split("-").map(word=>word.replace(/^./gi,word[0].toUpperCase()));
    let sentence=words.join("");
}

```


***
Напишите функцию filterRange(arr, a, b), которая принимает массив arr, ищет в нём элементы между a и b и отдаёт массив этих элементов.

Функция должна возвращать новый массив и не изменять исходный.
```javascript
let filterRange=(arr,a,b)=>{			      let filtered = [];
   arr.forEach(item=>{
    if(item>=a && item<=b){
      filtered.push(item);
   }
    });			
  return filtered;
}
```


***
Напишите функцию filterRangeInPlace(arr, a, b), которая принимает массив arr и удаляет из него все значения кроме тех, которые находятся между a и b. То есть, проверка имеет вид a ≤ arr[i] ≤ b.

Функция должна изменять принимаемый массив и ничего не возвращать.

```javascript
let filterRangeInPlace(arr,a,b)=>{
  arr.forEach(item=>{
   if(item>=a && item<=b){
      arr.splice(
       arr.indexOf(item,0),1);
   }
  });
}
```
***
Сортировать в порядке по убиванию:

```javascript
arr.sort((a,b)=>{
   return a-b;
}).reverse();
```

***
У нас есть массив строк arr. Нужно получить отсортированную копию, но оставить arr неизменённым.

Создайте функцию copySorted(arr), которая будет возвращать такую копию.

```javascript
let copySorted = arr=>arr.slice().sort();
```