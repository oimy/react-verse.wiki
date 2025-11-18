# useState

> useState는 컴포넌트에 state 변수를 추가할 수 있는 React Hook입니다. - [react.dev](https://ko.react.dev/reference/react/useState)

값이 변경되면, 화면의 렌더링에 영향을 주는 걸 상태라고 부릅니다.
이 프로젝트에서는 행성들입니다. 행성 내부의 위치가 변경되면 그에 맞춰서 화면이 리렌더링되어야 하기 때문이죠.

```typescript
const [planets, setPlanets] = useState<Planet[]>(initialPlanets);
```

만약 아래처럼 행성 내부 정보를 보기 위한 문서를 만들었다면

```typescript
return (
    <table>
        <tbody>
            {planets.map((planet) => (
                <tr>
                    <td>{planet.name}</td>
                    <td>{planet.position.x.toLocaleString()}</td>
                    <td>{planet.position.y.toLocaleString()}</td>
                    <td>{planet.position.z.toLocaleString()}</td>
                    <td>{planet.velocity.x.toLocaleString()}</td>
                    <td>{planet.velocity.y.toLocaleString()}</td>
                    <td>{planet.velocity.z.toLocaleString()}</td>
                </tr>
            ))}
        </tbody>
    </table>
);
```

_name, position 등이 변경될 때마다_ 화면은 변경된 값을 보여줄 것이고 - 이게 바로 리렌더링입니다.
내부적으로 DOM을 비교해서 변경된 부분에 대해 다시 그려주는 것이죠.
