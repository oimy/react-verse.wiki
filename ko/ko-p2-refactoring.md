먼저 엔티티를 생각보았습니다.
코드를 열심히 분석해본 결과, 두 개의 주요한 엔티티를 찾았죠.

공통적으로 위치, 속도, 가속도를 표현하는 x, y, z이 있었습니다.

##### models/point.ts

```typescript
export default interface Point {
    x: number;
    y: number;
    z: number;
}
```

이를 위해 팩토리 클래스도 만들어줬죠.
기본값 생성, 외부 인자를 받아서 생성, 복사를 수행하도록 했습니다.

##### utils/point-factory.ts

```typescript
export class PointFactory {
    static zero(): Point {
        return {
            x: 0,
            y: 0,
            z: 0,
        };
    }

    static create(x: number, y: number, z: number): Point {
        return { x, y, z };
    }

    static copy(point: Point) {
        return { x: point.x, y: point.y, z: point.z };
    }
}
```

그리고 당연하게도 행성이 있습니다.

##### models/planet.ts

```typescript
export default interface Planet {
    id: number;
    name: string;
    mass: number;
    radius: number;
    position: Point;
    velocity: Point;
}
```

저 위치와 속도를 만드는 로직이 조금 다르더군요.
그래서 두 개 팩토리 클래스로 분리했습니다.

##### utils/point-factory.ts

```typescript
export class PlanetPositionFactory {
    upper: Point;
    lower: Point;

    private constructor(upper: Point, lower: Point) {
        this.upper = upper;
        this.lower = lower;
    }

    static withBound(upper: Point, lower: Point): PlanetPositionFactory {
        if (upper.x < lower.x || upper.y < lower.y || upper.z < lower.z) {
            throw new Error("bound error");
        }
        return new PlanetPositionFactory(upper, lower);
    }

    random(): Point {
        return {
            x: Math.random() * (this.upper.x - this.lower.x) + this.lower.x,
            y: Math.random() * (this.upper.y - this.lower.y) + this.lower.y,
            z: Math.random() * (this.upper.z - this.lower.z) + this.lower.z,
        };
    }

    randomMany(count: number): Point[] {
        return Array.from({ length: count }, () => this.random());
    }

    randomByRadius(radius: number, scaleZ: number): Point {
        const angle = Math.random() * 2 * Math.PI;
        return {
            x: radius * Math.cos(angle),
            y: radius * Math.sin(angle),
            z: Math.random() * scaleZ,
        };
    }
}

export class PlanetVelocityFactory {
    velocity: number;

    constructor(baseVelocity: number) {
        this.velocity = baseVelocity;
    }

    static withVelocity(velocity: number): PlanetVelocityFactory {
        if (-100 > velocity || velocity > 100) {
            throw new Error("expect a safe velocity");
        }
        return new PlanetVelocityFactory(velocity);
    }

    random(): Point {
        const angle = Math.random() * 2 * Math.PI;
        return {
            x: -this.velocity * Math.sin(angle) * (1 + Math.random() * 0.1 - 0.05),
            y: this.velocity * Math.cos(angle) * (1 + Math.random() * 0.1 - 0.05),
            z: Math.random() * 0.05 - 0.025,
        };
    }

    randomMany(count: number): Point[] {
        return Array.from({ length: count }, () => this.random());
    }
}
```

수학적으로 아직 이해가 되진 않고, 상수가 여전히 쓰이기 때문에 몇 가지 고쳐야될 부분들이 보이지만 일단 넘어가기로 합니다.

다음은 좌표와 속도를 계산해주는 물리 엔진입니다.
기존 코드를 보니까 중력 상수와 dt를 사용했더군요. 일단 용어를 수정하고 나머지를 옮겼습니다.
|기존 용어|변경된 용어|
|---|---|
|G (gravitational constant) | gravity|
|dt (delta time) | tick|

##### utils/orbit-engine.ts

```typescript
import type Planet from "../models/planet";
import type Point from "../models/point";
import { PointFactory } from "./point-factory.utils";

export default class OrbitEngine {
    gravity: number;
    tick: number;

    constructor(gravity: number, tick: number) {
        this.gravity = gravity;
        this.tick = tick;
    }

    createNextPlanets(planets: Planet[]): Planet[] {
        const newPlanets = Array.from(planets);
        const accelerations: Point[] = Array.from<Point>({ length: newPlanets.length }).map(() => PointFactory.zero());

        for (let i = 0; i < newPlanets.length; i++) {
            for (let j = 0; j < newPlanets.length; j++) {
                if (i === j) {
                    continue;
                }

                const p1 = newPlanets[i];
                const p2 = newPlanets[j];

                const dx = p2.position.x - p1.position.x;
                const dy = p2.position.y - p1.position.y;
                const dz = p2.position.z - p1.position.z;

                const distanceSquare = dx * dx + dy * dy + dz * dz;
                const distance = Math.sqrt(distanceSquare);

                if (distance > p1.radius + p2.radius) {
                    const accelerationMagnitude = (this.gravity * p2.mass) / distanceSquare;

                    accelerations[i].x += accelerationMagnitude * (dx / distance);
                    accelerations[i].y += accelerationMagnitude * (dy / distance);
                    accelerations[i].z += accelerationMagnitude * (dz / distance);
                }
            }
        }

        for (let i = 0; i < newPlanets.length; i++) {
            newPlanets[i].velocity.x += accelerations[i].x * this.tick;
            newPlanets[i].velocity.y += accelerations[i].y * this.tick;
            newPlanets[i].velocity.z += accelerations[i].z * this.tick;

            newPlanets[i].position.x += newPlanets[i].velocity.x * this.tick;
            newPlanets[i].position.y += newPlanets[i].velocity.y * this.tick;
            newPlanets[i].position.z += newPlanets[i].velocity.z * this.tick;
        }

        return newPlanets;
    }
}
```

마지막으로 행성이 보이지 않는 바깥을 벗어나면 다시 원 위치로 돌아오게끔 만들어주는 초기화 클래스도 만들어줬죠.

##### utils/orbit-resetter.ts

```typescript
import type Planet from "../models/planet";
import type Point from "../models/point";
import { PointFactory } from "./point-factory.utils";

export default interface OrbitResetter {
    reset(targetPlanet: Planet, originalPlanet: Planet): void;
    resetMany(targetPlanets: Planet[], originalPlanets: Planet[]): void;
    check(planet: Planet): boolean;
}

export class BoundPositionOrbitResetter implements OrbitResetter {
    upper: Point;
    lower: Point;

    constructor(upper: Point, lower: Point) {
        this.upper = upper;
        this.lower = lower;
    }

    check(planet: Planet): boolean {
        return (
            this.upper.x < planet.position.x ||
            planet.position.x < this.lower.x ||
            this.upper.y < planet.position.y ||
            planet.position.y < this.lower.y
        );
    }

    reset(targetPlanet: Planet, originalPlanet: Planet): void {
        if (this.check(targetPlanet)) {
            targetPlanet.position = PointFactory.copy(originalPlanet.position);
        }
    }

    resetMany(targetPlanets: Planet[], originalPlanets: Planet[]) {
        for (let i = 0; i < targetPlanets.length; i++) {
            if (!this.check(targetPlanets[i])) {
                continue;
            }
            const foundPlanets = originalPlanets.filter((planet) => planet.id === targetPlanets[i].id);
            if (foundPlanets.length == 0) {
                continue;
            }
            targetPlanets[i].position = PointFactory.copy(foundPlanets[0].position);
            targetPlanets[i].velocity = PointFactory.copy(foundPlanets[0].velocity);
        }
    }
}
```

1차 리팩토링이 끝났습니다.
이제 훅을 사용해서 캔버스에 그려봅시다.
