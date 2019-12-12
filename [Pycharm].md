## Debugger
* [2019.12.11] 2019.1 초과버전에서는 views.py 의 debugger 가 작동하지 않는 버그가 있다.
    * 2019.1 버전 이하 버전으로 다운그레이드 시도 (https://www.jetbrains.com/pycharm/download/other.html)[https://www.jetbrains.com/pycharm/download/other.html]
---
## Python console
* [2019.12.12] python 3.8 버전으로 실행시 동작하지 않는 버그가 있다. (아직 3.8 버전 적용이 안되었다고) 
    * 해당 프로젝트의 python interpreter 버전을 3.7 이하로 낮춘다. (venv 를 아예 삭제하고 다시 설정해도 한동안 Python console 은 3.8 버전으로 실행되었다. 두세번 시도하니 적용됨.)