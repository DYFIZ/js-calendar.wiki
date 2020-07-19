>  String.prototype.capitalize


***

<code>
let capitalize = str => str.replace(/^./gi,str[0].toUpperCase());
</code>

***
> Напишите функцию camelize(str), которая преобразует строки вида «my-short-string» в «myShortString».
<code>
let camalize=(str)=>{
				let words=str.split("-").map(word=>word.replace(/^./gi,word[0].toUpperCase()));
				let sentence=words.join("");
				
			}
</code>
