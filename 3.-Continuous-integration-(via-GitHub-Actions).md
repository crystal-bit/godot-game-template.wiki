Godot Game Template triggers automatic build process for each new commit made on the main branch.

It will be enabled by default if you created a project following [the instructions in the readme](https://github.com/crystal-bit/godot-game-template#start-a-project-with-godot-game-template).

Continuous Integration is achieved thanks to:
- https://github.com/aBARICHELLO/godot-ci
- https://github.com/croconut/godot-multi-builder
- https://github.com/josephbmanley/butler-publish-itchio-action

## Where to find the builds

:one: Open the **Actions** tab from your repo.

![Actions tab](https://user-images.githubusercontent.com/6860637/101259299-5f2df900-3728-11eb-949b-5cf976077536.png)

:two: Select a commit from this list.

![Screenshot from 2020-12-05 18-31-10](https://user-images.githubusercontent.com/6860637/101259271-2d1c9700-3728-11eb-8590-42273d4ebb42.png)

:three: Download the builds.

![Screenshot from 2020-12-05 18-37-17](https://user-images.githubusercontent.com/6860637/101259385-e8453000-3728-11eb-8d88-cb9ada63272d.png)

## Automatic itch.io deploy

:one: Open the **Settings** tab in your repo
![1](https://user-images.githubusercontent.com/72763162/113701633-ad540880-96d8-11eb-90d5-ca65bbc6c72f.png)

:two: Open the **secrets** tab
![2](https://user-images.githubusercontent.com/72763162/113701657-b513ad00-96d8-11eb-84d4-4e77f9713dbf.png)

:three: Set up three secrets: `BUTLER_CREDENTIALS` (with your itch.io api key), `ITCH_GAME` (with your game name), `ITCH_USER` (with your itch.io username)
![3](https://user-images.githubusercontent.com/72763162/113701662-b7760700-96d8-11eb-8ccd-10f5944f5e7b.png)

:four: Open `godot-game-template/.github/workflows/push-export.yml`
![4](https://user-images.githubusercontent.com/72763162/113701668-b9d86100-96d8-11eb-961e-647bbfcfe05e.png)

:five: Change itch.io to true in line 11

:six: Enjoy automatic itch.io export!
[Here](https://user-images.githubusercontent.com/72763162/113707728-99140980-96e0-11eb-8872-3e79b0886884.mp4) a video tutorial

[![](https://res.cloudinary.com/marcomontalbano/image/upload/v1617735030/video_to_markdown/images/google-drive--1QW5N7uHaf9iFS1YHFh8RbK5vj8Q1Rj1r-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://user-images.githubusercontent.com/72763162/113707728-99140980-96e0-11eb-8872-3e79b0886884.mp4 "")
## Android release export
:one: Open the **Settings** tab in your repo

:two: Open the **secrets** tab

:three: Set up three secrets: `K8S_SECRET_RELEASE_KEYSTORE_BASE64` ( with the base64 version of the release key), `K8S_SECRET_RELEASE_USER` (with the user of your key) `K8S_SECRET_RELEASE_PASSWORD` (with the password of your key)

:four: Open `godot-game-template/.github/workflows/push-export.yml`

:five: Change release android to true in line 12

:six: Enjoy automatic android release export!

## Disable CI

Delete `.github/workflows/push-export.yml` or move it to another folder.

You can create a `disabled` folder and move `push-export.yml` into it:
`.github/workflows/disabled/push-export.yml`

## Trigger builds with Dispatch

You can use Dispatch Export to trigger builds with custom parameters.

:one: Open the **Actions** tab from your repo.

![Actions tab](https://user-images.githubusercontent.com/6860637/101259299-5f2df900-3728-11eb-949b-5cf976077536.png)

:two: In the left menu, click Dispatch Export.

![dispatch export section](https://user-images.githubusercontent.com/18181786/119219391-bac42700-babb-11eb-960f-30745bf43b73.png)

:three: Click the "Run workflow" button on the right hand side.

:four: Setup your run parameters and click "Run workflow" to build.

![run workflow menu](https://user-images.githubusercontent.com/18181786/119219387-b5ff7300-babb-11eb-9ef6-50d35ec351ed.png)
