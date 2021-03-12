```
<html>
<head>
<link rel="stylesheet"
	href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css">
<title>Welcome</title>
</head>
<body>
	<nav class="navbar navbar-expand    navbar-dark bg-dark">
		<div class="container">
			<div class="navbar-header">
				<a class="navbar-brand" href="./welcome.jsp">Home</a>
			</div>
		</div>
	</nav>

        // 변수 greeting, tagline에 각각 문자열을 저장하도록 선언문 태그 작성, 전역변수(어디서나 호출하여 사용 가능)
	<%!String greeting = "Welcome to Web Shopping Mall";
	String tagline = "Welcome to Web Market!";%>

        // 웹 페이지의 제목을 표현하도록 부트스트랩 CSS 작성
	<div class="jumbotron">
		<div class="container">
			<h1 class="display-3">
				<%=greeting%>
			</h1>
		</div>
	</div>

        // 웹 페이지의 본문을 표현하도록 부트스트랩 CSS 작성
	<div class="container">
		<div class="text-center">
			<h3>
				<%=tagline%>
			</h3>
		</div>
		<hr>
	</div>
	
        // 웹 페이지의 바닥글 @ WebMarket 을 표현하도록 부트스트랩 CSS 작성
	<footer class="container">
		<p>&copy; WebMarket</p>
	</footer>

</body>
</html>
```

http://getbootstrap.com
http://bootstrapk.com