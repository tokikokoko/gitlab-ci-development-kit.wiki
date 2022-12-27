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

# With Trigger

```ts
import {
  Jobs,
  Root,
} from "https://raw.githubusercontent.com/tokikokoko/gitlab-ci-development-kit/main/lib.ts";

const is_deploy = !!(Deno.env.get("IS_DEPLOY"));
const env = Deno.env.get("ENV");
const path = Deno.args[0];

if (is_deploy && !(env)) {
  console.error("デプロイする際には ENV の設定が必要です。");
  Deno.exit(1);
}

const root = new Root();
root.stages = ["test", "build", "deploy"];

const jobs = new Jobs();

jobs.addJob("test-3", {});

if (is_deploy) {
  jobs.addJob("build-hoge", {
    stage: "build",
    ...(env === "prod" ? { tags: ["production"] } : null),
    image: {
      name: "debian:11-slim",
    },
    script: [
      `echo "building..."`,
      `sleep 20`,
      `echo "complete!"`,
    ],
  });
  jobs.addJob("deploy-hoge", {
    stage: "deploy",
    image: {
      name: "debian:11-slim",
    },
    script: [
      `echo "deploy progress..."`,
      `sleep 10`,
      `echo "complete!"`,
    ],
  });
} else {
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
}

root.jobs = jobs;

console.log(root.toYaml());

if (path) {
  await Deno.writeTextFile(path, root.toYaml());
}
```

## .gitlab-ci.yml

```yml
stages:
  - build
  - test

generate-config:
  stage: build
  image:
    name: denoland/deno:latest
  allow_failure: true
  script:
    - deno run --allow-env --allow-write generate.ts ./child.yml
  artifacts:
    paths:
      - child.yml

child-pipeline:
  stage: test
  trigger:
    include:
      - artifact: child.yml
        job: generate-config
  needs:
    - job: generate-config
      artifacts: true
```