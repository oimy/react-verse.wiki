# useEffect

> useEffect는 외부 시스템과 컴포넌트를 동기화하는 React Hook입니다. - [react.dev](https://ko.react.dev/reference/react/useEffect)

useEffect는 useState의 환상의 짝꿍입니다. 이 훅은 등록된 상태를 감시하고, 변경이 발생했을 때 콜백 함수를 실행시킵니다.

-   컴포넌트가 화면에 추가되었을 때 설정 코드가 동작합니다 (마운트 시).
-   의존성이 변경된 컴포넌트가 리렌더링 될 때마다 아래 동작을 수행합니다.
    -   먼저 정리 코드가 오래된 props와 state와 함께 실행됩니다.
    -   이후, 설정 코드가 새로운 props와 state와 함께 실행됩니다.
-   컴포넌트가 화면에서 제거된 이후에 정리 코드가 마지막으로 실행됩니다 (마운트 해제 시).

useEffect가 강력한 이유는 상태를 업데이트하기에 최적의 모델이기 때문입니다.

```typescript
const [planets, setPlanets] = useState<Planet[]>(initialPlanets);
const [trajectories, setTrajectories] = useState<{ id: number; points: Point[] }[]>(...);

useEffect(() => {
    // 2
    const animate = (timestamp: number) => {
        ...
        setTrajectories((prev) => {...});
        setPlanets(nextPlanets);
        ...
    };
    animationFrameRef.current = requestAnimationFrame(animate);

    // 3
    return () => {
        if (animationFrameRef.current) {
            cancelAnimationFrame(animationFrameRef.current);
        }
    };

    // 1
}, [initialPlanets, orbitEngine, planets, orbitResetter]);
```

1번의 의존성에서 planets을 주목해주세요.
`setPlanets`을 호출해서 새로운 planets을 저장하다면 - 상태 변경이 일어나는 모양이 됩니다.
따라서 useEffect에 등록된 콜백 함수 `() => {...}`가 실행되는 것이죠!

2번의 설정 함수에서 `setPlanets(nextPlanets);`에 주목해주세요.
`animate` 함수가 실행되면, planets에 대한 상태 변경이 일어납니다.
그럼 리렌더링이 일어나고 - 설정 함수가 다시 호출되죠.

3번에서 정리 함수는 '설정함수가 실행되기 전'에 호출됩니다. 그리고 이전 상태를 가지고 실행되기 때문에 - 새로 설정하기 전 정리한다는 그 의미와 알맞죠.
따라서 cancelAnimationFrame 함수로 기존의 AnimationFrame을 제거하는 용으로 사용했습니다. 중복되서 실행되면 곤란하니까요.
