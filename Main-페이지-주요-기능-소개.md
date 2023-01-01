# 📌Main

### ✔️ Session 유무에 따라 Header 정보 변경
- 로그인 상태가 아닐 때는 header에 로그인 버튼을 보이고, 로그인 상태일 때는 Session ID / 로그아웃 버튼이 보이도록 한다.
- 로그아웃 버튼을 클릭하여 로그아웃을 했을 때 기존에 보고 있던 페이지를 유지한다.

#### 💻 code
<details>
<summary>title.jsp</summary>

```
<!-- 로그인 유무에 따른 로그인/로그아웃 -->
     <div class="login">
		<c:if test="${sessionScope.loginok==null}">
					<button type="button" id="loginbtn" class="btn btn-outline-white border-width-2 d-none d-lg-inline-block" data-bs-toggle="modal" data-bs-target="#ModalForm" style="position:relative; z-index:999; background-color: #339EB2; border: 0px; color: white;">로그인</button>
		</c:if>
		<c:if test="${sessionScope.loginok!=null}">
			<span onclick="location.href='${root}/member/mypage?num=${memnum }'"><i class="fa-solid fa-user" style="color: #fff; font-size: 15pt; cursor: pointer; position:relative; z-index:999;"></i></span>&nbsp;&nbsp;
			<b style="color: white;">${sessionScope.myid }님 로그인 중</b>&nbsp;&nbsp;
			<button type="button" class="btn btn-info btn-m" onclick="location.href='${root}/login/logoutprocess'" style="position:relative; z-index:999; background-color: #339EB2; border: 0px; color: white;">로그아웃</button>
		</c:if>
    </div>

```

</details>

#### 📷 View
<details>
    <summary>로그인/로그아웃 Image</summary>
<img alt="로그인로그아웃" src="https://user-images.githubusercontent.com/106582252/210175305-230f3277-9218-4481-b7e4-19f74205d28e.gif"></img>
</details>

### ✔️ 영화진흥위원회 박스오피스 API를 활용하여 박스오피스 순위 출력
- JSON 방식을 활용하여 하루 전의 박스오피스 순위를 불러온다.
- 조건문을 통해 순위 증감을 표시한다.

#### 💻 code
<details>
    <summary>main.jsp</summary>

```
		//박스오피스 순위 조회
		$.ajax({
			method:"get",
			type:"json",
			url:"https://kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=7c712641a1205c3d6608343c0c561641&targetDt="+dateString,
			success:function(res){
				console.log(res);
				
				var result = "";
					result +="<div>";
					result +="<table class='table table-dark table-hover' style='border:1px solid black; box-shadow:inset 0 0 8px #deb13a; width:400px; color: white; text-align:center;'>";
						result +="<caption class='s1' style='caption-side: top; color: white; font-size:1.8em; font-weight: 500; text-align:center;'>박스오피스 순위<span style='font-size:0.5em;'>("+year+"."+month+"."+day+")</span></caption>";
						result +="<tr>";
							result +="<th style='background-color:#339EB2; width:100px;'>순위</th>";
							result +="<th style='background-color:#339EB2; width:300px;'>영화</th>";
						result +="</tr>";

						
					//1위부터 10위까지 순위와 제목 출력
					for(var i=0; i<10; i++){
						
					var s = res.boxOfficeResult.dailyBoxOfficeList[i];
					
					//순위 증감
					if(s.rankInten==0){
						rankIn = "(<span>-";
					}else if(s.rankInten>0){
						rankIn = "(<span style='color:red;'>▲</span>"+s.rankInten;
					}else{
						rankIn = "(<span style='color:blue;'>▼</span>"+s.rankInten;
					}

						result +="<tr>";
							result +="<td>"+s.rank+"위"+rankIn+")</td>";
							result +="<td>"+s.movieNm+"</td>";
						result +="</tr>";
					}
					result +="</table>";
					result +="</div>";
				
				//div에 출력
				$(".boxoffice").html(result);
				
			}
		});
		
	});
```

</details>

#### 📷 View
<details>
    <summary>박스오피스 Image</summary>
<img alt="박스오피스" src="https://user-images.githubusercontent.com/106582252/210175733-09670b5e-dc7b-4b42-bc92-f1ed89d468e2.png"></img>
</details>

### ✔️ 영화 포스터 슬라이드 및 페이지 이동
- DB에 저장되어 있는 영화 포스터를 carousel로 4개씩 보여주고 화살표를 누르면 다음 영화 포스터가 나온다.
- 포스터에 hover 했을 때 보이는 상세보기, 예매하기 버튼을 누르면 영화의 상세페이지, 예매 페이지로 이동한다. 

#### 💻 code
<details>
    <summary>main.jsp</summary>

```
	<!-- 영화 리스트 캐러셀-->
	<div class="container" style="float: right; width: 75%; margin-top: 30px;">
		<div class="row">
			<div class="col-6">
				<p class="mb-3 s1" style="color: white; font-family: Noto Sans KR; font-weight: 500; font-size: 1.8em;">최신 개봉작</p>
			</div>
			<div class="col-6 text-right">
				<a class="btn btn-primary mb-3 mr-1"
					href="#carouselExampleIndicators_movie" role="button" data-slide="prev">
					<i class="fa fa-arrow-left"></i>
				</a> <a class="btn btn-primary mb-3 "
					href="#carouselExampleIndicators_movie" role="button" data-slide="next">
					<i class="fa fa-arrow-right"></i>
				</a>
			</div>
			<div class="col-12">
				<div id="carouselExampleIndicators_movie"
					class="carousel slide carousel-fade" data-ride="carousel">

					<div class="carousel-inner">
						<div class="carousel-item active">
							<div class="row">

								<!-- 4개 반복문 -->
								<c:forEach var="movie" items="${mlist }" begin="0" end="3">
									<div class="col-md-3 mb-3">
										<div class="card" style="width: 250px; border: 0px solid black;" >
											<div class="hovertest">
											<img class="img-fluid" alt="100%x280" src="../save/${movie.poster}" style="width: 280px;">
												<div class="cardbtn" style="text-align: center;">
												<button class="btn btn-m detailbtn" type="button" style="background-color: #339EB2; color: white;" onclick="location.href='${root}/movie/detail?num=${movie.num }'">상세보기</button>	
												&nbsp;&nbsp;
												<button class="btn btn-m bookbtn" type="button" style="background-color: #503396; color: white;" onclick="location.href='${root}/book/list'">예매하기</button>	
												</div>
											</div>
											<div class="card-body">
												<h5 class="card-title" style="font-family: Noto Sans KR; text-align: center;">${movie.name }</h5>
												<div style="text-align: center;">개봉일: <fmt:formatDate value="${movie.opendate }" pattern="yyyy.MM.dd"/></div>
											</div>
	
										</div>
									</div>
								
								</c:forEach>
							</div>
						</div>
						<!-- 첫 캐러셀 3개 end -->
						
						<!-- 다음 페이지 캐러셀 3개 start -->
						<div class="carousel-item">
							<div class="row">

								<!-- 4개 반복문 -->
								<c:forEach var="movie" items="${mlist }" begin="4" end="7">
									<div class="col-md-3 mb-3">
										<div class="card" style="width: 250px; border: 0px solid black;">
											<div class="hovertest">
											<img class="img-fluid" alt="100%x280" src="../save/${movie.poster}" style="width: 280px;">
												<div class="cardbtn" style="text-align: center;">
												<button class="btn btn-m detailbtn" type="button" style="background-color: #339EB2; color: white;" onclick="location.href='${root}/movie/detail?num=${movie.num }'">상세보기</button>	
												&nbsp;&nbsp;
												<button class="btn btn-m bookbtn" type="button" style="background-color: #503396; color: white;" onclick="location.href='${root}/book/list'">예매하기</button>	
												</div>
											</div>
											<div class="card-body">
												<h5 class="card-title" style="font-family: Noto Sans KR; text-align: center;">${movie.name }</h5>
												<div style="text-align: center;">개봉일: <fmt:formatDate value="${movie.opendate }" pattern="yyyy.MM.dd"/></div>
											</div>
	
										</div>
									</div>
								
								</c:forEach>

							</div>
						</div>
						<!-- 두번째 캐러셀 end -->
						<!-- 세번째 캐러셀 start-->
						<div class="carousel-item">
							<div class="row">

								<!-- 4개 반복문 -->
								<c:forEach var="movie" items="${mlist }" begin="8" end="10">
									<div class="col-md-3 mb-3">
										<div class="card" style="width: 250px; border: 0px solid black;">
											<div class="hovertest">
											<img class="img-fluid" alt="100%x280" src="../save/${movie.poster}" style="width: 280px;">
												<div class="cardbtn" style="text-align: center;">
												<button class="btn btn-m detailbtn" type="button" style="background-color: #339EB2; color: white;" onclick="location.href='${root}/movie/detail?num=${movie.num }'">상세보기</button>	
												&nbsp;&nbsp;
												<button class="btn btn-m bookbtn" type="button" style="background-color: #503396; color: white;" onclick="location.href='${root}/book/list'">예매하기</button>	
												</div>
											</div>
											<div class="card-body">
												<h5 class="card-title" style="font-family: Noto Sans KR; text-align: center;">${movie.name }</h5>
												<div style="text-align: center;">개봉일: <fmt:formatDate value="${movie.opendate }" pattern="yyyy.MM.dd"/></div>
											</div>
	
										</div>
									</div>
								
								</c:forEach>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
```

</details>

#### 📷 View
<details>
    <summary>영화 포스터 슬라이드 Image</summary>
<img alt="포스터 슬라이드" src="https://user-images.githubusercontent.com/106582252/210175856-6f23290e-45a0-44f6-b370-83419037e395.gif"></img>
</details>


