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

## Location
허드가 표시되는 화면의 좌표 벡터입니다<br>
내부적인 연산을 통해 이를 실제 디스플레이의 translation으로 변환합니다

x,y는 좌표, z는 레이어를 의미합니다. 레이어값이 클수록 앞에 표시됩니다<br>
왼쪽 상단 좌표가 (0,0), 오른쪽 하단 좌표가 (1920,1080)입니다

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9413e8a5-367d-4e39-a6fe-d638cb90f53b" />

허드의 중앙이 좌표의 기준이 됩니다<br>
16:9비율이 아닌 모니터에 대해서는 Alignment를 확인하세요

```
{_d}.setLocation(960,540,0)
set {_v} to {_d}.getLocation()
```


## Scale
허드의 크기입니다<br>
허드가 화면에 보이지 않는다면 x,y값이 너무 작지는 않은지 확인하세요<br>

z는 대부분의 상황에서 1로 고정해도 무방합니다<br>
```
{_d}.setScale(100,100,1)
{_d}.setScale(200,200,1,5) #5틱 보간
```

## Alignment
허드의 정렬 방식입니다

<img width="500" height="1000" alt="image" src="https://github.com/user-attachments/assets/432acdac-24e9-41ef-a973-05852791bd2a" />

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/2f223e64-f7e9-43ca-bc1f-61363a796c60" />


**CENTER LEFT RIGHT UNALIGNED** 가 존재합니다
```
{_d}.setAlignment(DisplayHud.HudAlignment.LEFT)
```
