# useContext

> useContext는 컴포넌트에서 Context를 읽고 구독할 수 있는 React Hook입니다. - [react.dev](https://react.dev/reference/react/useContext)

context = 전역 상태입니다.

컴포넌트 상단에 배치한다면, 하위 컴포넌트는 useContext를 사용해서 context를 읽을 수 있습니다.
그리고 저는 먼저 상수에 적용시킬 겁니다.

스크램블 코드에서는 다음과 같이 상수를 찾을 수 있습니다.

```typescript
const G = 0.000005;
const DT = 100;
const CANVAS_SIZE = 900;
const TRAIL_LENGTH = 150;
const NUM_PLANETS = 10;
const BASE_RADIUS = 200;
```

그리고 함수에서도 몇 가지 상수가 보입니다.

```typescript
const createManyBodySystem = (num) => {
    const planets = [];
    const initialMass = 50;
    const planetRadius = 7;
    ...

const ManyBodySimulation = () => {
    const [planets, setPlanets] = useState(initialPlanets);
    const [trajectories, setTrajectories] = useState(...));

    const [zoom, setZoom] = useState(1.0);
    const [offset, setOffset] = useState({ x: 0, y: 0 });

    const canvasRef = useRef(null);
    const animationFrameRef = useRef(null);
    const mouseDownRef = useRef(false);
    const lastMousePosRef = useRef({ x: 0, y: 0 });

    const PROJECTION_DISTANCE = 500;
    ...
```

더 있겠지만, 우선 여기까지만 찾아보고 - 정리부터 해봅니다.

먼저 context를 만들어봅니다.

### Space Context

| variable | description            |
| -------- | ---------------------- |
| gravity  | gravitational constant |
| tick     | time delta             |

### Canvas Context

| variable | description   |
| -------- | ------------- |
| width    | canvas width  |
| height   | canvas height |

### Planet Context

| variable   | description |
| ---------- | ----------- |
| baseMass   | base mass   |
| baseRadius | base radius |

### Camera Context

| variable | description |
| -------- | ----------- |
| zoom     |             |
| offset   |             |

가이드에 따라 Context를 만들어줍니다.

````typescript
import { createContext } from "react";

const PlanetContext = createContext({ baseMass: 50, baseRadius: 200 });

export default PlanetContext;
```ㅍ

그리고 useContext를 통해 읽습니다.
아직 상위 컴포넌트에 Provider를 주지 않았으므로 초깃값(defaultValues) `{ baseMass: 50, baseRadius: 200 }`이 사용됩니다.

```typescript
import { useContext } from "react";
import PlanetContext from "./contexts/planet-context";

const spaceContext = useContext(SpaceContext);
````
