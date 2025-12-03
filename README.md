# HTMLCSSJAVASCRIPT
Something about frontend..
<!-- <html>
  <head>
    <style>
      body{
        background-image:url( "https://th.bing.com/th/id/R.cc1d6bb12f341b618f6d8d2632f2a78a?rik=8tekSpiFRq3jhg&riu=http%3a%2f%2fwww.pixelstalk.net%2fwp-content%2fuploads%2f2016%2f07%2fDownload-Free-Pictures-3840x2160.jpg&ehk=ZfChm9icVrVUFSnPnWsPaf7qOQGA9l1qj0BRZx4lTzE%3d&risl=&pid=ImgRaw&r=0");
        background-size: contain;
        background-repeat: no-repeat;
        background-position: center;
        background-attachment: fixed;
        color:aqua;
        text-align: center;
        font-family: Arial, Helvetica, sans-serif;
      }
      table{
        width: 80%;
        border-collapse: collapse;
        margin: 20px auto;
        font-family: Arial, Helvetica, sans-serif;
      }
      th,td{
        padding: 20px;
        border: 1px solid green;
        text-align: center;
      }
      th{
        background-color: gray;
      }
      td:hover{
        background-color: blue;
        cursor: pointer;
      }
    </style>
  </head>
  <body>
    <h1>welcome to my page</h1>
    <p>this page hasfull ofs</p>
    <table>
      <th>name</th>
      <th>class</th>
      <th>subject</th>
      <tr>
        <td>shobhit</td>
        <td>22</td>
        <td>cse</td>
      </tr>
      <tr>
        <td>xyz</td>
        <td>44</td>
        <td>pppp</td>
      </tr>

    </table>
  </body>
</html> -->
<!-- <html>
  <head>
    <style>
      body{
        background-color: lightblue;
        font-family: Arial, Helvetica, sans-serif;
      }
      h2{
        text-align: center;
        color: darkblue;
      }
      form{
        background-color: white;
        width: 300px;
        margin: auto;
        padding: 20px;
        border-radius: 10px;

      }
      input{
        width: 100%;
        padding: 5px;
        margin: 5px;

      }
      button{
        width: 100%;
        background-color: blue;
        color: white;
        padding: 8px;
        border: none;
        border-radius: 5px;

      }
    </style>
    </head>
    <boby>
      <h2>Student Registration Form</h2>
      <form>
        <b>Name:</<br>
        <input type="text" name="name"><br>
        Email:<br>
        <input type="email" name="email"><br>
        Password:<br>
        <input type="password" name="password"><br><br>
        <button type="submit">submit</button>
        
      </form>
    </boby>
</html> -->
<!-- 

    </style>
    <body>
      <h1>Welcome to External CSS Demo</h1>
      <p>This paragraph is styled using external css file</p>
    <button>click me</button>
    </body><html>
  <link rel="stylesheet" href="external.css">
  <head>
    <style>
      button{
        background-color: blueviolet;
        color:aliceblue;
        padding: 20px;
        border-radius: 8px;
        cursor:pointer;
      }
      button:hover{
        background-color: yellow;
      }
  </head>
</html> -->
<!-- <html>
  <head>
    <script>
      function myfunction() {
        document.getElementById("demo").innerHTML="paragraph changed.";
      
      }

    </script>
  </head>
  <body>
    <h2>Demo javascript in head</h2>
    <p id="demo">paragraph.</p>
    <button type="button" onclick="myfunction()">click me</button>
    <h1 id="heading">what we discuss in example?</h1>
    <p>this is normal paragraph</p>
    <button type="button" onclick='document.getElementById("heading").innerHTML="using javascript"'>click me</button>
   <h3>javascript string operation</h3>
   <h4>the + operator </h4>
   <p>adding a number and string,return a string</p>
   <p id="demo"></p>
   <script>
    let x=5+5;
    let y="5"+5;
    let z="hello"+5;
    document.getElementById("demo").innerHTML=x + "<br"
   </script>
  </body>
</html> -->
<!-- <html>
  <body>
    <script>
      let a=10;
      let b=5;
      document.write("<h3>airthmatic operator:</h3>");
      document.write("a+b="+(a+b)+"<br>");
      document.write("a-b="+(a-b)+"<br>");
      document.write("a*b="+(a*b)+"<br>");
      document.write("a/b="+(a/b)+"<br>");
      document.write("a%b="+(a%b)+"<br>");
      document.write("a**b="+(a**b)+"<br>");
      document.write("++a="+(++a)+"<br>");
      document.write("--b="+(--a)+"<br>");
      let x=10;
      document.write("<h3>increment operator:</h3>");
       x += 5; document.write("x += 5 --"+ x + "<br>");
       x -= 2; document.write("x -= 2 --"+ x +"<br>");
       x *= 3; document.write("x *= 3 --"+ x +"<br>");
       x /= 4; document.write("x /= 4 --"+ x +"<br>");
         document.write("<h3>comparison operator:</h3>");
      document.write("a==b--"+(a==b)+"<br>");
      document.write("a===b--"+(a===b)+"<br>");
      document.write("a!=b--"+(a!=b)+"<br>");
      document.write("a!==b--"+(a!==b)+"<br>");
      document.write("a>b--"+(a>b)+"<br>");
      document.write("a<b--"+(a<b)+"<br>");
      
    </script>
  </body>
</html> -->
<!-- <html>
  <head>
    
      <script>
        p=44
        q=77
      document.write(p+q)
      </script>
    
  </head>
</html> -->
<!-- <html>
  <head>
    <title><button> example</button></title>
 </head>   
<body style="text-align: center; margin: 50px;">
      <h2 id="heading">Welcome to My Page!!</h2>
      <button onclick="ShowAlert()">Show Alert</button>
      <button onclick="ChangeText()">Change Text</button>
      <button onclick="ChangeColor()">Change Color</button>
      <script>
        function ShowAlert(){
          alert("Hello! this is an alert massage.");

        }
        function ChangeText(){
          document.getElementById("heading").innerHTML="the text has been changed!";
        }
        function ChangeColor(){
          document.body.style.background="lightblue"
        }
      </script>

</body>

</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Button example</title>
</head>
<body style="text-align: center; font-family:Arial, Helvetica, sans-serif ; margin-top: 50px;">
 <p id="demo"></p> 
 <script>
  document.getElementById("demo").innerHTML=typeof "hello"+" "+ type of 43+" "+ type of true+" "+ typeof 4.6
 </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h1>java script if else</h1>
  <p> time based greeting:</p>
  <p id="demo"></p>
  <script>
    const hour =new Date().getHours();
    let greeting;
    if (hour<18){
      greeting="good day";
    }else{
      greeting="good evening";
    }
    document.getElementById("demo").innerHTML=greeting;
  </script>
</body>
</html> -->
<!-- <html>
  <head>
    <body>
      <script>
        const student ={
  fullname:"shobhit",
  age:20,
  cgpa:8,
};
document.write(student["age"])
document.write(typeof(student))
document.write(student["fullname"]+"<br>")
let a=5;
let b=10;
let c=5;
document.write(a+b,b+c)


      </script>
    </body>
  </head>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h2>java script confirm example</h2>
  <button onclick="showconfirm()">click me</button>
  <p id="result"></p>
  <script>
    function showconfirm(){
      let userchoice=confirm("do you want to continue")
      if (userchoice){
        document.getElementById("result").innerHTML="you clicked ok let continue";
      }else{
        document.getElementById("result").innerHTML="you clicked cancel.stopped";
      }
    }
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script>
    let userchoice=confirm("do you want to continue")
    if (userchoice){
      alert("you click ok now continue")

    }
    else{
      alert("you clicked cancel stopped")
    }
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h2>java script prompt example</h2>
  <button onclick="askname()">click to enter your name</button>
  <p id="message"></p>
  <script>
    function askname(){
      let name = prompt("please enter your name:");
      if (name==null||name===""){
        document.getElementById("message").innerHTML="you didn't enter your name"
      }else{
        document.getElementById("message").innerHTML="Hello, "+name+"!welcome to my website"
      }
    }
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script>
    let x=5;
    document.write(x+"<br><br>")
    x++;
    document.write(x +"<br>")
    let y=9;
    document.write(y+"<br><br>")
    y--;
    document.write(y)
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h2>working with object,properties and method</h2>
  <script>
    var car= {
      brand:"Toyota",
      color:"red",
      start: function(){
        return "the"+this.color+" "+this.brand+"car has started.";
      }


    };
    document.write( "car brand: "+ car.brand+"<br>");
    document.write( "car color: "+ car.color +"<br>");
    document.write("<b>using method:</b><br>");
    document.write(car.start()+"<br>");
    let student={
      name:"shobhit",
      age:99
    };
    document.write("<b>orignal object:</b>"+JSON.stringify(student)+"<br><br>");
    student.city="pune";
    document.write("<b>after adding property:</b>"+JSON.stringify(student)+"<br><br>")
    delete student.age;
    document.write("<b>after deleting age propertty:</b>"+JSON.stringify(student)+"<br><br>")

  </script>
  
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  
  <script>
    let marks=prompt("enter your number");
    marks=Number(marks);
    if (marks>= 90){
      document.write("grade:A+");
    }
    else if (marks>=75){
    document.write("grade:A");
    }
    else if (marks >=50){
      document.write("grade:B");
    }
    else{
      document.write("grade:Fail");
    }
  </script>
  
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script>
    let day=prompt("enter the no.between 1 to 7");
    day=Number(day);
    switch(day){
      case 1:
        document.write("tday is monday");
        break;
        case 2:
          document.write("tday is tuesday");
          break;
          case 3:
            document.write("tday is wednesday");
            break;
            //complete upto 7
            default:
              document.write("invalid input");

    }
  </script>
  
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h2>javascript loop string</h2>
  <script>
    document.write("<br><b>using for loop:</b><br>");
    let j=1;
    while (j<=5){
      document.write("number:"+j+"<br>");
      j++
    }
    document.write("<br><b>using do while loop:</b></br>");
    let k=6;
    do{
      document.write("number:"+k+"<br>");
      k++;
    }while(k<=15);

  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script>
    for (let i=1; i<=5; i++){
      for(let j=1; j<=5; j++){
        document.write(j+ " ");
      }
      document.write("<br>")
    }
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <script>
    function showmessage(){
      alert("shobhit");
    }
  </script>
</head>
<body>
  
    
    <button onclick="showmessage()">click me</button>
  
</body>
</html> -->
<!-- <!DOCTYPE html>
<html>
<head>
  <title>Best Practice Example</title>
</head>
<body>
  <h2 id="text">Welcome!</h2>

  <script>
    document.getElementById("text").style.color = "blue";
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<script>
  function ChangeColor(){
    document.getElementById("box").style.background="lightgreen";
  }
  function resetColor(){
    document.getElementById("box").style.background="lightgray";
  }
  function showMessage(){
    let value=document.getElementById("myselect").value;
    document.getElementById("output").innerHTML=
    "you select: "+value;
  }
</script>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <div id="box"
  style="width: 200px;height: 80px;padding: 10px;background: lightgray;"
  onmouseover="ChangeColor()"
  onmouseout="resetColor()"></div><br>
  <select id="myselect" onchange="showMessage()">
    <option value="">select one </option>
    <option value="apple">apple</option>
    <option value="mango">mango</option>
    <option value="banana">banana</option>
  </select>
  <p id="output"></p>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <script>
    function keydownevent(){
      document.getElementById("msg").innerHTML="a key is pressed(keydown)";
    }
    function keyupevent(){
      document.getElementById("msg").innerHTML="a key has been released(keyup)";
    }
  </script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h2>type is the box</h2>
  <input type="text" onkeydown="keydownevent()" onkeyup="keyupevent()">
  <p id="msg"></p>
  
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h3>on focus,onblur,and doubleclick example </h3>
  name:
  <input type="text" id="name"
  onfocus="this.style.background='yellow'"
  onblur="this.style.background='white'"
  ondblclick="this.style.background='lightgray'">
  
</body>

      
   
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h2 id="title">Hello</h2>
    <p class="info">Paragraph One</p>
    <p class="info">Paragraph Two</p>
    <p>Normal Paragraph</p>
    <button onclick="demo()">Click Me</button>
    <script>
        function demo() {
            //1. getElementById
            document.getElementById("title").innerHTML = "Changed using ID";
            //2. getElementByClassName
            let cls = document.getElementsByClassName("info");
            cls[0].style.color = "blue";
            cls[1].style.color = "green";
            //3. getElementByTagName
            let tags = document.getElementsByTagName("p");
            tags[2].style.fontWeight = "bold";
            //4. querySelector
            document.querySelector(".info").style.background = "Yellow";
            //5. querySelectorAll
            let allp = document.querySelector("p");
            allP[0].innerHTML = "Updated first paragraph!";""
        }
    </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script>
        function validateForm() {
            // Get values
            let name = document.getElementById("name").value;
            let email = document.getElementById("email").value;
            let pass1 = document.getElementById("pass1").value;
            let pass2 = document.getElementById("pass2").value;
            let age = document.getElementById("age").value;
            //Required field check
            if (name === "") {
                alert("Name is required!");
                return false;
            }
            //Email format check (simple pattern)
            let pattern = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;
            if (!email.match(pattern)) {
                alert("Please enter a valid email address!");
                return false;
            }
            //Password match check
            if (pass1 !== pass2) {
                alert("Password does not match!");
                return false;
            }
            //Number range check(allowed 18-60)
            if (age < 18 || age > 60){
                alert("Age must be between 18 and 60.");
                return false;
            }
            alert("Form submitted successfully!");
            return true;
        }
    </script>
</head>
<body>
    <h3>Form validation Example</h3>
    <form onsubmit="return validateForm()">
        Name: <input type="text" id="name"><br><br>
        Email: <input type="text" id="email"><br><br>
        Password: <input type="password" id="pass1"><br><br>
        Confirm Password: <input type="password" id="pass2"><br><br>
        Age (18-60): <input type="number" id="age"><br><br>
    <input type="submit" value="Submit">  
    </form>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <p id="demo">Oringanl Text</p>
    <button onclick="changebtn()">Click Me</button>
    <button id="addBtn">Add new element</button>
    <button id="removeBtn">Remove element</button>
    <script>
        //1.addeventlistner
        document.getElementById("addBtn").addEventListener("click", function() {
            //2.innerHTML to add element
            document.body.innerHTML += "<p>This is a new paragraph added.</p>";
            //3.style
            document.getElementById("demo").style.color="red";
        });
        //4.createElement
        let newp=document.createElement("p");
        newp.innerText="This is created using createElement.";      
        document.getElementById("removeBtn").addEventListener("click", function() {
            document.body.appendChild(newp);
            //5.removeChild
            document.body.removeChild(newp);
        });
    </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <h1 id="title">welcome to dom element</h1>
  <p id="para">ihis is paragraph</p>
  <div id="box" style="border: 1px solid black; padding: 10px;margin-top: 10px;"></div>
  <p>this is a <span id="highlight" >highlight span</span>inside a paragraph</p>
  <p>
    visit:<a id="mylink" href="https://google.com">goolge</a>
  </p>
  <button onclick="updateElement()">click to updte</button>
  <script>
    function updateElement(){
      document.getElementById("title").innerHTML="Dom element uodate!";
      document.getElementById("para").style.color="blue";
      document.getElementById("highlight").style.fontWeight="bold";
      document.getElementById("box").style.backgroundColor="lightyellow";
      document.getElementById("myLink").innerHTML="open google";
    }
  </script>
</body>
</html> -->
<!-- <!DOCTYPE html>
<html lang="en">
<head>
 
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="style.css">
  <title>Document</title>
</head>
<body>
  <h2 id="heading">WELCOME TO DOM HTML</h2>
  <button onclick="changeStyle()">Change style</button>
  <button onclick="addElement()"> add new paragraph</button>
  <button onclick="removeElement()">remove last paragraph</button>
  <div id="box">
    <p class="info">this is paragraph1</p>
    <p class="info">this is paragraph 2</p>

  </div>
  <script>
function ChangeText(){
  document.getElementById("heading").innerHTML="text change using dom::";
}
function changeStyle(){
  document.getElementById("heading").style.color="blue";
  document.getElementById("heading").style.fontSize="30px";
}
function addElement(){
  let newP=document.createElement("p");
  newP.innerHTML = "new para added";
  document.getElementById("box").appendChild(newP);

}
function removeElement(){
  let box=document.getElementById("box");
  box.removeChild(box.lastChild);
}
  </script>
  
</body> -->
</html>
