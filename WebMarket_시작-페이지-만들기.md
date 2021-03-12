### `<nav>` 
navigation의 약어로, 다른 페이지에 대한 링크를 제공하는 영역이다.
* `<header>` 내의 메뉴, home, about, contact us, 목차, 색인 등을 설정한다.  
> 반드시 header 내에 있어야 하는 것은 아니다.
* 특정한 페이지에서 외부로 나가는 링크를 그룹화 하여 연결할 때 `<nav>`를 통해 묶어 줄 수 있다.
> 예) 메뉴는 해당 페이지로 이동하는 역할을 함. 이때 전체 묶음을 `<nav>`를 통해 만들어낼 수 있다..
* 메뉴를 묶을 경우 보통 `<nav>` 사용.
* `<nav>` `</nav>` 안에는 `<ol>`, `<ul>`이 삽입되어 사용되는 경우가 많음.

### `<div>`
division의 약어로 아무것도 나타내지 않는 Contents 영역을 설정한다.
* 의미가 없기 때문에 다양한 상황에서 사용할 수 있다.
* CSS 및 JS를 삽입해서 `<div>`가 존재하는 영역을 찾고, 스타일링을 하거나 제어를 할 수 있는 영역을 설정하려는 경우에 많이 활용한다.
> 꾸미기 위한 목적으로 많이 사용되며 CSS를 통해 스타일링을 하기 전에는 Contents나 Layout에 어떠한 영향도 주지 않는다.
>> Block level 요소


***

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

[참고 블로그](https://blog.naver.com/webdeveloping/222211151965)

http://getbootstrap.com
http://bootstrapk.com