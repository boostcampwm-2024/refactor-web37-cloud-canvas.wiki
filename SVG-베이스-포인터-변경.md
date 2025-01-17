# 문제
클라우드 리소스의 2d와 3d의 svg가 서로 달랐기 때문에 위치는 동일하지만 실질적으로 그려지는 모습이 다른 문제가 발생하였다.

<img width="287" alt="image" src="https://github.com/user-attachments/assets/7e1bf065-d548-4382-b246-cfc4196d3ad3" />
<img width="237" alt="image" src="https://github.com/user-attachments/assets/cd29062f-23b7-4fa4-b5d3-38c7a427164b" />

따라서 2d에서 3d로 변환할 때 svg마다 일정 크기(Z축)만큼 이동 연산이 필요했는데 각 리소스의 3d svg를 분석하여 그려지는 기준 좌표를 노드가 위치하는 좌표를 기준으로 그려지도록 변경

<img width="964" alt="image" src="https://github.com/user-attachments/assets/00c6f63a-a11b-48e0-ba74-edba0f2cb406" />

간단한 블록같은 형태는 아래와 같은 공식으로 해결하였지만 복잡한 svg는 직접적으로 값을 구해서 svg를 이동하는 형태로 변경하였습니다.

- 간단한 SVG(Block)
```typescript
export const calculateBlockFacePoints = (size: Required<GridSize>) => {
    const { cols, rows, depth } = size;

    const halfW = GRID_WIDTH_3D / 2;
    const halfH = GRID_HEIGHT_3D / 2;
    const screenDepth = GRID_HEIGHT_3D * depth;

    const topLeft = {
        x: 0,
        y: -screenDepth,
    };

    const topRight = {
        x: cols * halfW,
        y: cols * halfH - screenDepth,
    };

    const bottomRight = {
        x: cols * halfW - rows * halfW,
        y: cols * halfH + rows * halfH - screenDepth,
    };

    const bottomLeft = {
        x: -rows * halfW,
        y: rows * halfH - screenDepth,
    };

    const topFacePoints = [topLeft, topRight, bottomRight, bottomLeft];
    const leftFacePoints = [
        bottomLeft,
        { x: bottomLeft.x, y: bottomLeft.y + screenDepth },
        { x: bottomRight.x, y: bottomRight.y + screenDepth },
        bottomRight,
    ];
    const rightFacePoints = [
        topRight,
        bottomRight,
        { x: bottomRight.x, y: bottomRight.y + screenDepth },
        { x: topRight.x, y: topRight.y + screenDepth },
    ];

    return { topFacePoints, leftFacePoints, rightFacePoints };
};
```
- 복잡한 SVG
```typescript
import Stroke from '@/components/Svg/Stroke';
import { GRID_WIDTH_3D } from '@/constants';
import { GridSize } from '@/types';

type Storage3DProps = {
    size: Required<GridSize>;
};

function Storage3D(props: Storage3DProps) {
    const { size } = props;

    //INFO: 상수 숫자:= svg가 Grid에 맞게 조정하기 위한 값
    const adjustPoint = {
        x: -(GRID_WIDTH_3D / 2) * size.cols + 13.687, //(13.687 := 128 - 100.626)
        y: -62.137, //(-1.155 * 2 - 74 + (114.54 - 100.367) )
    };

    return (
        <svg
            x={adjustPoint.x}
            y={adjustPoint.y}
            width="100.626"
            height="115.695"
        >
            <path
                fill="#4286c5"
                d="M50.313 1.155v56.693L99.41 29.501z"
                fillRule="evenodd"
            ></path>
            <path
                fill="#26527b"
                d="m1.215 29.501 49.098 28.347V1.155z"
                fillRule="evenodd"
            ></path>
            <path fill="none" stroke="#020406" d="M50.313 1.155v56.693"></path>
            <path
                fill="#26527b"
                d="M50.313 57.847 99.41 29.501l-24.549 70.866-24.548 14.173z"
                fillRule="evenodd"
            ></path>
            <path
                fill="#326ca2"
                d="m1.215 29.501 49.098 28.347v56.692l-24.55-14.173z"
                fillRule="evenodd"
            ></path>
            <path
                fill="none"
                stroke="#0e1e2d"
                d="m1.215 29.501 49.098 28.347L99.41 29.501 50.313 57.848v56.692"
            ></path>
        </svg>
    );
}

```
