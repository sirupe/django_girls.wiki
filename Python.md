## model field 속성
    * nullable 설정하기
        - CharField 및 TextField = `blank=True` -> `null=True` 는 넣지 말자. 실수로 입력하게 되면 "데이터 없음" 에 대해 None 과 문자열 없음 두 값을 가지게 된다.
        - 다른 Field = `null=True, blank=True`
        - * null 은 DB 와 와 관련되어 있고 blank 는 유효성과 관련되어 있다(form.is_valid()가 호출될 때 폼 유효성 검사에 사용된다.) 
## 유용한 링크
  * [파이썬 팁](https://ddanggle.gitbooks.io/interpy-kr/content/)
  * [Blank and null](https://wayhome25.github.io/django/2017/09/23/django-blank-null/)
  * [모델관계](https://nachwon.github.io/django-relationship/)