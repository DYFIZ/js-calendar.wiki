>  String.prototype.capitalize


***

```javascript
let capitalize = str => str.replace(/^./gi,str[0].toUpperCase());
```

***
> Напишите функцию camelize(str), которая преобразует строки вида «my-short-string» в «myShortString».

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
let filterRange=(arr,a,b)=>{			      let filtered = [];				arr.forEach(item=>{
if(item>=a && item<=b){			          filtered.push(item);			  }				});			
return filtered;
}
```