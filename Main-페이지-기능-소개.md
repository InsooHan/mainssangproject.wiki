# 📌Main

### ✔️ Session 유무에 따라 Header 정보 변경
- 로그인 상태가 아닐 때는 header에 로그인 버튼을 보이고, 로그인 상태일 때는 Session ID / 로그아웃 버튼이 보이도록 한다.
- 로그아웃 버튼을 클릭하여 로그아웃을 했을 때 기존에 보고 있던 페이지를 유지한다.

### 💻 code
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