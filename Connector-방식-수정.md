# 문제
기존에는 상,하,좌,우의 경우만 커넥터 포인터를 계산 하였는데 svg의 형태가 각기 다르고 연결되는 위치가 다른 svg가 있는 문제가 있었다. 또한 실질적으로 svg 크기보다 작은 content를 가지고 있는 svg는 선분 연결 부분과의 공백이 존재하는 문제가 있었다.

<img width="119" alt="image" src="https://github.com/user-attachments/assets/ab1ad5ee-59b9-4e96-b6d4-d72558bc9663" />

<img width="68" alt="image" src="https://github.com/user-attachments/assets/7e2badcb-8fa7-47bf-b395-6b60afe5c5c7" />

<img width="426" alt="image" src="https://github.com/user-attachments/assets/3b967f69-32d2-417a-9e71-6ffd71cbaac9" />


# 해결 과정
원래는 각 svg마다 가지고 있는 경계선 그리고 있는 <polyline />을 통해서 mouse down 이벤트로 충돌을 감지하려고 하였지만 마우스를 움직일 때마다 DOM에 접근하는 것이 좋지 못한다고 판단하여, 직접적으로 각 리소스마다 connector의 위치를 넣을 수 있도록 적용하였다. 이를 적용하니 커넥터의 위치를 커스텀할 수 있어서 직접적으로 커넥터의 위치를 변경할 수 있었다. 또한 svg와 선분간의 빈 공간의 위치도 해결할 수 있었다.

![image](https://github.com/user-attachments/assets/a7255e23-478f-45aa-81e1-380aa5745ce9)

<img width="744" alt="image" src="https://github.com/user-attachments/assets/c6c702f2-4bd4-4e73-967b-cea6bb788542" />

