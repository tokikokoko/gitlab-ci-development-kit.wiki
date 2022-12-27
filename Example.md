# Example

```ts
import {
  Jobs,
  Root,
} from "https://raw.githubusercontent.com/tokikokoko/gitlab-ci-development-kit/main/lib.ts";

const path = Deno.args[0];

const root = new Root();
root.stages = ["test", "build", "deploy"];

const jobs = new Jobs();

jobs.addJob("test-1", {
  image: {
    name: "debian:11-slim",
  },
  script: [
    `echo "hoge"`,
  ],
  stage: "test",
});
jobs.addJob("test-2", {
  image: {
    name: "debian:11-slim",
  },
  script: [
    `echo "fuga1"`,
    `echo "fuga2"`,
  ],
  stage: "test",
});

root.jobs = jobs;

console.log(root.toYaml());

if (path) {
  await Deno.writeTextFile(path, root.toYaml());
}
```

## Output

```yml
# deno run --allow-env --allow-write example.ts

test-1:
  image:
    name: 'debian:11-slim'
  script:
    - echo "hoge"
  stage: test
test-2:
  image:
    name: 'debian:11-slim'
  script:
    - echo "fuga1"
    - echo "fuga2"
  stage: test
stages:
  - test
  - build
  - deploy
```