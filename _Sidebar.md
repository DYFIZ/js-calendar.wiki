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

***
Создайте функцию конструктор Calculator, которая создаёт «расширяемые» объекты калькулятора.

Задание состоит из двух частей.

Во-первых, реализуйте метод calculate(str), который принимает строку типа "1 + 2" в формате «ЧИСЛО оператор ЧИСЛО» (разделено пробелами) и возвращает результат. Метод должен понимать плюс + и минус -.

Пример использования:

let calc = new Calculator;

alert( calc.calculate("3 + 7") ); // 10
Затем добавьте метод addMethod(name, func), который добавляет в калькулятор новые операции. Он принимает оператор name и функцию с двумя аргументами func(a,b), которая описывает его.

Например, давайте добавим умножение *, деление / и возведение в степень **:
```javascript
let powerCalc = new Calculator;
powerCalc.addMethod("*", (a, b) => a * b);
powerCalc.addMethod("/", (a, b) => a / b);
powerCalc.addMethod("**", (a, b) => a ** b);

let result = powerCalc.calculate("2 ** 3");
alert( result ); // 8
```


```javascript

function Calculator(){
  let methods=[];
  this.calculate=(str)=>{
    let params=str.split(" ");
    let operator=params.find(el=>isNaN(el*3));
params.splice(params.indexOf(operator),1);
    methods.forEach(item=>{
    if(item.name===operator){
    item.fn.apply(null,params);
}				 });
}; 
			 
this.addMethod=(name,fn)=>{
methods.push({"name":name,"fn":fn});};
}
```

***

У вас есть массив объектов user, и в каждом из них есть user.name. Напишите код, который преобразует их в массив имён.

Например:

let vasya = { name: "Вася", age: 25 };
let petya = { name: "Петя", age: 30 };
let masha = { name: "Маша", age: 28 };

let users = [ vasya, petya, masha ];

let names = /* ... ваш код */

alert( names ); // Вася, Петя, Маша

```javascript
let arr=[{name:"Vasya",age:25},{name:"Petya",age:23},{name:"Masha",age:21}];
let names=arr.map(item=>item.name);		
```


***
Напишите функцию sortByAge(users), которая принимает массив объектов со свойством age и сортирует их по нему.

```javascript
let vasya = { name: "Вася", age: 25 };
let petya = { name: "Петя", age: 30 };
let masha = { name: "Маша", age: 28 };

let arr = [ vasya, petya, masha ];
```
```javascript

function sortByAge(persons){
let res=new Array();
if(!Array.isArray(persons)){
throw new Error("argument isn't array");
}
let age=persons.map(item=>item.age).sort();
age.forEach(function(ageItem,index){
res[index]=persons.find(item=>item.age===ageItem);				});
return res;
}
```
***
У вас есть массив объектов user, и у каждого из объектов есть name, surname и id.

Напишите код, который создаст ещё один массив объектов с параметрами id и fullName, где fullName – состоит из name и surname.

```javascript
let userMapped=arr.map(item=>{
item.fullName=item.name+item.surname
delete item.name;
delete item.surname;
 return item;
});
			
```

***
Напишите функцию shuffle(array), которая перемешивает (переупорядочивает случайным образом) элементы массива.

Многократные прогоны через shuffle могут привести к разным последовательностям элементов. 
```javascript
Object.defineProperty(Array.prototype, 'shuffle', {
value: function() {
for (let i = this.length - 1; i > 0; i--) {
const j = Math.floor(Math.random() * (i + 1));
[this[i], this[j]] = [this[j], this[i]];}
return this;
}
});
```

***
Напишите функцию getAverageAge(users), которая принимает массив объектов со свойством age и возвращает средний возраст.

```javascript
let getAverageAge=function(users){
let userMapped=users.reduce((acc,item,index,users)=>acc+item.age,0);
return Math.floor(userMapped/=users.length);	
}

```

***
Напишіть функцію яка фідфільтровує масив та робить його елементи унікальними

```javascript
Object.defineProperty(Array.prototype,'unique',{
			value: function(){
		    let self=this;
			self.forEach(function(item){
			//out("foreach:"+str);
			let filteredIndex=[];
			
			
			self.forEach(function(el,index){	 
			   if(item===el){
			    filteredIndex.push(index);
			   }
			});
			
			
			
			if(filteredIndex.length>1){
			   for(let i=1;i<filteredIndex.length;i++){
			      self.splice(filteredIndex[i],1);
			   }
			}
			
			});
			
			
			
			return self;
			}
		});
```