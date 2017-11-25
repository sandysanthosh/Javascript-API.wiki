Welcome to the Javascript-API wiki!

* 

Event in Javascript:

onClick-Button
onChange-Drop Down(Change Color)
OnmouseOver-Zoomout onmouseout-ZoomOut
onKeydown-


var a=document.getElementById().value;
document.getElementById().innerHTML=a;


CharAt();
charCodeAt(); //ASCII Unit Code
fromCharCode();  //ASCII to char


String:

indexOf();
LastIndexOf();
LocalCompare();  //both variable same return zero
match();  //
replace("man","women");  // 
varm result=String.replace(/man/g,"women");  //regEX
search(/learn/i);    //Case-sensitive
slice(5,18);
split(;);
SubString(5,11);
.toLowerCase();
.toUpperCase();
trim->To remove white Space


number to string:

(50+50).toString();


Date:

<script>
 document.getElementById("mydemo").innerHTML=Date();
</script>

date:
year,month,hours,second,milliseconds

new Date()
new Date(milliseconds)
new Date(dateString)
new Date(year,monthm,day,hours,minutes,seconds,milliseconds)

01 january,1970


today:

var today=new Date();
document.getElementById("mydemo").innerHTML=today.getDay();   // mon-0 tuesday-1
document.getElementById("mydemo").innerHTML=today.getDate();
document.getElementById("mydemo").innerHTML=today.getFullYear();  //2015
document.getElementById("mydemo").innerHTML=today.getMonth(); //jan-0 feb-1


compare two date:

var today=new Date();
var someotherday=new Date();
var compare;
someotherday.setFullYear(2020,10,20);

if(someotherday>today)
{
compare="today is before";
}
else
{
compare="today is after";
}
 


for:
for in:
while:
do while:
switch:

Hositing - variable use after declare;


JSON IN JAVASCRIPT:

Java Script object notation

json example:

{
"employee";[
"firstname":"jones","lastname:"jason"},
"fisrname":"santhosh","lastname":"kumar"}
]
}

data in name/values pairs
data is separated by commas
curly braces hold object
square bracket hold arrays

validation Api:

CheckValidity:

min=500 max=500 required

lesser than 500 error
greater than 500 error
required empty return error





























