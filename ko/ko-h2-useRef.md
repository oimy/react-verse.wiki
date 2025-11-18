# useRef

> useRef는 렌더링에 필요하지 않은 값을 참조할 수 있는 React Hook입니다. - [react.dev](https://ko.react.dev/reference/react/useRef)

즉 useRef의 결과인 ref는 값을 변경해도 렌더링을 일으키지 않습니다

-   (렌더링할 때마다 재설정되는 일반 변수와 달리) 리렌더링 사이에 정보를 저장할 수 있습니다.
-   (리렌더링을 촉발하는 state 변수와 달리) 변경해도 리렌더링을 촉발하지 않습니다.
-   (정보가 공유되는 외부 변수와 달리) 각각의 컴포넌트에 로컬로 저장됩니다.

## DOM

useRef가 가지는 특성 때문에 저는 주로 DOM을 조작할 때 사용합니다.
이번 프로젝트에서는 canvas에 적용했죠.

```typescript
const canvasRef = useRef<HTMLCanvasElement>(null);

return <canvas ref={canvasRef} ... />
```

만약에 없었으면 어떻게 되었을까요?

-   일반 변수로 만들었으면 렌더링할 때마다 재설정되었을 것입니다.
-   state로 만들었으면 변경 시 리렌더링을 촉발했을 겁니다.
-   외부에서 읽어온다면, 다른 컴포넌트에 노출될 우려가 있습니다.

canvasRef.current에는 `HTMLCanvasElement`가 들어있습니다.
이걸 통해서 우리는 캔버스를 마음대로 조작할 수 있죠. 예를 들어 캔버스에 그림을 그리는 건 다음과 같이 만들었습니다.

```typescript
const drawPlanets = useCallback(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    ctx.clearRect(0, 0, canvasContext.width, canvasContext.height);
    ctx.fillStyle = "#111111";
    ctx.fillRect(0, 0, canvasContext.width, canvasContext.height);

    ...
}, [...])
```

## Value

행성의 다음 위치를 구해서 상태를 저장하는 animate 함수가 있습니다.

```typescript
const animate = () => {
    const nextPlanets: Planet[] = orbitEngine.createNextPlanets(planets);
    orbitResetter.resetMany(nextPlanets, initialPlanets);
    setTrajectories((prev) => { ... });
    setPlanets(nextPlanets);
    animationFrameRef.current = requestAnimationFrame(animate);
};
```

`requestAnimationFrame`으로 등록한 `animate` 콜백 함수는 다음 화면 프레임이 계산되기 전에 호출됩니다.
자기 자신에서 등록하고 있으니, 무한 재귀를 수행할 것입니다.

이때 - 여기서 중간에 딜레이를 넣고 싶어졌습니다. 너무 빠르면 오히려 어지럽더군요.

`requestAnimationFrame` 함수는 콜백 함수에게 실행될 당시의 타임스탬프(ms)를 인자로 제공합니다.

```typescript
const animate = (timestamp: number) => { ... }
```

이제 다음 번에 실행할 타임스탬프와 현재 타임스탬프를 비교해서, 딜레이를 줄 수 있겠죠. 따라서 다음 번에 실행할 타임스탬프를 만들기 위해 useRef를 만들어줍니다.

```typescript
const lastUpdateTimeRef = useRef(0);
const updateInterval = useRef(30);
```

그리고 로직을 만들면 완성!

```typescript
const animate = (timestamp: number) => {
    if (timestamp >= lastUpdateTimeRef.current + updateInterval.current) { // 이전에 실행된 시간 + 시간 간격과 비교!
        const nextPlanets: Planet[] = orbitEngine.createNextPlanets(planets);
        orbitResetter.resetMany(nextPlanets, initialPlanets);
        setTrajectories((prev) => { ...});
        setPlanets(nextPlanets);
        lastUpdateTimeRef.current = timestamp; // 상태를 업데이트한 당시의 타임 스탬프를 저장
    }
    animationFrameRef.current = requestAnimationFrame(animate);
};
```
