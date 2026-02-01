# 구현
DisplayHud는 패킷을 이용한 가짜 디스플레이를 플레이어에게 탑승시켜서 화면에 표시합니다
# 요소
DisplayHud를 플레이어의 화면에 표시하려면 spawn을 필수적으로 해야합니다<br>
```{_d}.spawn(player,"test")```<br>
player는 허드를 표시할 대상, "test"는 이 허드의 id입니다

```set {_d} to DisplayHud.getHud(plaeyr,"test")```
로 허드를 다시 가져올 수 있고,

