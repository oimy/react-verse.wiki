# useCallback

> useCallback은 리렌더링 간에 함수 정의를 캐싱해 주는 React Hook입니다. - [react.dev](https://ko.react.dev/reference/react/useCallback)

우리는 간혹 아래처럼 컴포넌트 안에 함수를 만들어 적용합니다.
주로 이벤트 핸들러 함수를 만들지만, 이번에는 행성을 그려주는 함수를 만들어봤어요.

```typescript
export default function PlanetPage() {
    ...

    const drawPlanets = () => {
        const canvas = canvasRef.current;
        if (!canvas) return;
        const ctx = canvas.getContext("2d");
        if (!ctx) return;

        ctx.clearRect(0, 0, canvasContext.width, canvasContext.height);
        ctx.fillStyle = "#111111";
        ctx.fillRect(0, 0, canvasContext.width, canvasContext.height);

        trajectories.forEach((t) => {
            const planet = planets.find((p) => p.id === t.id);
            if (!planet || t.points.length < 2) return;

            ctx.beginPath();
            ctx.strokeStyle = "gray";
            ctx.lineWidth = 2;

            const firstPoint: Point = t.points[0];
            ctx.moveTo(firstPoint.x, firstPoint.y);

            for (let i = 1; i < t.points.length; i++) {
                if (
                    Math.abs(t.points[i].x - t.points[i - 1].x) > 100 ||
                    Math.abs(t.points[i].y - t.points[i - 1].y) > 100
                ) {
                    ctx.moveTo(t.points[i].x, t.points[i].y);
                }
                const point: Point = t.points[i];
                ctx.lineTo(point.x, point.y);
            }
            ctx.stroke();
        });

        const sortedPlanets = [...planets].sort((p1, p2) => p1.position.z - p2.position.z);
        sortedPlanets.forEach((planet) => {
            ctx.beginPath();

            ctx.arc(
                planet.position.x,
                planet.position.y,
                Math.max((planet.radius * (planet.position.z + 100)) / 100, 2),
                0,
                2 * Math.PI
            );
            ctx.fillStyle = "lightgray";
            ctx.fill();
        });
    };
}
```

그리고 useEffect를 만들어줍니다. drawPlanets의 useEffect 정책에 따라 의존성 배열에 넣어주어야만 합니다.

> Effect의 의존성을 “선택”할 수 없다는 점에 유의하세요. Effect 코드에서 사용하는 모든 반응형 값은 의존성으로 선언되어야 합니다. <br/>
> 반응형 값 에는 props와 컴포넌트 내부에 선언된 모든 변수나 함수들이 포함됩니다. - [react.dev](https://ko.react.dev/reference/react/useEffect#specifying-reactive-dependencies)

```typescript
    const drawPlanets = () => {
        ...
    }

    useEffect(() => {
        if (!planets) {
            return;
        }
        drawPlanets();
    }, [drawPlanets, planets]);
```

그리고 참사가 일어나죠.
컴포넌트 안에 정의된 함수 `drawPlanets`은 매렌더링마다 '함수값'이 변경됩니다.
그러므로 useEffect의 의존성으로 인해 이제 불가항력적으로 설정함수를 엄청나게 호출해댈겁니다.

따라서 다음과 같이 useCallback을 사용하여 함수값을 캐싱해두는 겁니다.
`[canvasContext.height, canvasContext.width, planets, trajectories]`가 변경되지 않으면, 함수값은 리렌더링되어도 계속 유지할 수 있는 것이죠.

```typescript
const drawPlanets = useCallback(() => {
        ...
    },
    [canvasContext.height, canvasContext.width, planets, trajectories]
)
```
