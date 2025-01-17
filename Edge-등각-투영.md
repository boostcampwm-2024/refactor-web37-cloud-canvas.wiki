# 문제
기존에는 Edge는 등각 투영되지 않은 문제가 있었다.

<img width="608" alt="image" src="https://github.com/user-attachments/assets/f173b658-f272-4b2a-9ab6-7b14f83ef08f" />

# 해결 과정

2d와 3d에서 사용하는 svg가 동일하기 때문에 등각투영 공식을 사용하면 적용될 줄 알았으나 마우스 위치는 2d 화면의 좌표를 기준으로 하고 있기 때문에 선분과 화살표가 바라보는 마우스 포인터도 등각투영된 위치를 기반으로 잡혀지는 문제가 발생하였다.

- 등각투영
```ts
const isoMatrix = new DOMMatrixReadOnly()
    .rotate(30)
    .skewX(-30)
    .scale(1, 0.8602);
```

https://github.com/user-attachments/assets/830205f4-873c-4ab5-864a-6033730665de

3d에서 마우스의 포인터에 등각투영의 공식의 역함수를 적용하면 선분이 바라보는 좌표가 역함수가 적용된 마우스 포인터를 기준이 되니 실질적으로 화면에 표시되는 선분이 바라보는 부분은 2d 마우스 좌표가 되겠다고 판단하여 적용하여 해결

```ts
const isoMatrixInverse = IsoMatrix.inverse();

const screenToIsoPoint = (x: number, y: number) => {
    const p = isoMatrixInverse.transformPoint({ x, y });
    return { x: p.x, y: p.y };
};

const calcEndPoint = (
    source: ScreenPoint,
    target: ScreenPoint,
    dimension: Dimension,
) => {
    //INFO: 역함수를 통해 위치 조정
    const isoFrom = screenToIsoPoint(source.x, source.y);
    const isoTo = screenToIsoPoint(target.x, target.y);

    const x1 = dimension === '3d' ? isoFrom.x : source.x;
    const x2 = dimension === '3d' ? isoTo.x : target.x;
    const y1 = dimension === '3d' ? isoFrom.y : source.y;
    const y2 = dimension === '3d' ? isoTo.y : target.y;

    return {
        source: { x: x1, y: y1 },
        target: { x: x2, y: y2 },
    };
};

```

https://github.com/user-attachments/assets/bacfc166-d1bf-4710-a4af-df933dd29f8a

