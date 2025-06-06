
# Project-side

All projects deployed via CodeDeploy require ~~Javascript~~ TypeScript code to be written, regardless of what language the original service is written in.

## Template

I've made a template to make bootstrapping infrastructure stuff easier. You'll need Copier to run it though.

The repository is [mercurialworld/chaeri-template](https://github.com/mercurialworld/chaeri-template), and includes all the [cursed workarounds](#notes) I've had to do for anything that isn't (the just as imperfect) NPM.

## Older method

#### TODO: proper documentation on .github and codedeploy folders

This is superseded by the above template, but I'll still keep it here so I can better understand things. I'll be copying folders straight from [Mafuyu](https://github.com/mercurialworld/mafuyu).

1. Initialize a Node.js project, and add dependencies: 

```sh
npm install mercurialworld/chaeri
npm install aws-cdk-lib constructs
npm install -D typescript # and possibly all the typed stuff with it...
```

2. Copy `cdk.json`.
3. From repo root, create `infrastructure` and `codedeploy` folders.

### `infrastructure` folder

4. Create `stack.ts`, where `Project` is the name of your project:

```ts
import * as cdk from "aws-cdk-lib";
import { CodeDeployApp, getRepoFromEnv } from "chaeri";
import { Construct } from "constructs";

export class ProjectStack extends cdk.Stack {
    constructor(scope: Construct, id: string, props: cdk.StackProps) {
        super(scope, id, props);

        new CodeDeployApp(this, "CodeDeploy", {
            githubRepo: getRepoFromEnv(),
            codedeployGitHubEnv: "codedeploy",
            onPremInstanceTag: "dreamcatching" // or whatever box you choose to deploy to
        });
    }
}
```

5. Create `index.ts`, where `Project` is the name of your project:

```ts
import * as cdk from "aws-cdk-lib";
import { ProjectStack } from "./stack";

const app = new cdk.App; 
new ProjectStack(app, "ProjectStack", {
    env: { account: "575108959833", region: "us-east-1" },
});
```

### `codedeploy` folder

The folder being moved to the premises.

5. Start by copying the `codedeploy` folder.
6. Modify `compose.override.yaml` and `compose.yaml` as needed for your project. These are Docker Compose files. You will want to work with these files if you want to build images, setting the `compose.yaml` in the repository root to refer to them.

### GitHub Actions

The actions are separated into build and deploy files. The build action creates the Docker image and the AWS CDK stack to make sure the project compiles, while the deploy action calls build, then tells the on-prem server to download and set up the files.

7. Copy the `.github` folder.
8. Modify the step in Line 128 of `.github/workflows/ci.yml` to your needs.

# GitHub environments

My projects rely on `codedeploy` and `aws-cdk` environments, with `docker` being optional. `codedeploy` would be the environment for any secrets you want in prod. `docker` is there for Docker image building.

# CI Repo side

1. Add a new line to the `repos` array in [`bin/chaeri.ts`](https://github.com/mercurialworld/chaeri/blob/main/bin/chaeri.ts):

```ts
repos: [
    { owner: "mercurialworld", repo: "chaeri", githubEnv: "aws-cdk" },
    { owner: "mercurialworld", repo: "mafuyu", githubEnv: "aws-cdk" },
    { owner: "mercurialworld", repo: <NEW PROJECT>, githubEnv: "aws-cdk" },
],
```

# Notes

1. [`pochasite`](https://github.com/mercurialworld/pochasite) is an experiment where I try out [Bun](https://bun.sh) as a package manager. There is... something quite interesting relating to `tsc` and `process.env` not being typed. [There is a fix](https://github.com/oven-sh/bun/issues/16887), but I chose, instead, to run `npm install` after `bun install` because I didn't want to rewrite parts of the CI library. [It's kinda cursed.](https://github.com/mercurialworld/pochasite/blob/3e11506d93beccb70ca8c58503166d8c541154ee/.github/workflows/deploy.yml#L53)
2. [`media-players`](https://github.com/mercurialworld/media-players) is yet another experiment in which I try out [Deno](https://deno.land) as a package manager. Unfortunately, [there currently isn't a way to install packages from GitHub repos, and there surely won't be any plans to do so if I'm reading this right](https://github.com/denoland/deno/discussions/24977), so I've had to do some... [questionable workarounds](https://github.com/mercurialworld/media-players/blob/f2a8214b26003f0ca20d422f7a23e22c68a6ee5c/deno.json#L7) there as well.

I hate developing in ECMAScript.
