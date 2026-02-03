# 구현
DisplayHud는 패킷을 이용한 가짜 디스플레이를 플레이어에게 탑승시켜서 화면에 표시합니다<br>
이 디스플레이는 매우 낮은 값의 y translation이 있어 리소스팩이 없다면 볼 수 없습니다
# 요소
DisplayHud를 플레이어의 화면에 표시하려면 spawn을 필수적으로 해야합니다<br>
```{_d}.spawn(player,"test")```<br>
player는 허드를 표시할 대상, "test"는 이 허드의 id입니다

```set {_d} to DisplayHud.getHud(player,"test")```
로 허드를 다시 가져올 수 있고,<br>
Display.getHuds(player)로 플레이어에게 표시되는 모든 허드를 가져올 수도 있습니다

