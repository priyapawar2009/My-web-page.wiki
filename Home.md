<html>
<head>
<style>
    h1 {text-align: center;}
    p {text-align: center;}
    div {text-align: center;}
</style> 
</head> 
<body>  
<h1 style="color:blue;">Central Library</h1>
<h2><marquee>Book lovers are Welcome to Central Library</marquee></h2>
<p style="text-align:center;">
<img src="https://i.pinimg.com/originals/10/87/da/1087dab7e789ced92e9bea078de3546b.jpg" width="900" height="200" style="vertical-align:middle">
</p>
<h3 style="color:red">Please enter book data here....</h3>

<form method="POST" action="">
   book id: <input type="text" name="bid"/>
   <br><br>
     book name: <input type="text" name="bname"/>
   <br><br>
       price: <input type="text" name="price"/>
   <br><br>
      Publication: <input type="text" name="publication"/>
   <br>
<br>
      <input type="submit">
   <br>
   <br>

</form>
<form method="GET" action="">

<button type="submit">search</button>

search book-enter book id:<input type="text" placeholder="Search.." name="search">
</form>
<a href="D:\flask programs\Templates\display.html">List of books</a>

</html>
