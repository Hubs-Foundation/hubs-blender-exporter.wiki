The Hubs scene debugger allows Blender users to easily iterate over assets creation without leaving Blender. You can use it to iterate over scenes, avatars or any other asset that you are planning to use in Hubs.

<p align="center"><img src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/d14db9dd-e095-4df7-980c-5cb20ec93d6a"/></p>

The debugger uses [Selenium](https://www.selenium.dev/) to create a browser instance where a Hubs room will be running. The add-on will export and update the room when using the debug local scene mode or spawn the Blender scene in Hubs if running in spawn object mode.

# Setup
## Installing dependencies
As the debugger depends on Selenium, first you'll need to install the selenium python dependencies for the debugger to work. You can do this from the Hubs add-on preferences.

<img width="802" alt="Screenshot 2023-12-18 at 13 47 41" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/fcec130d-c7a8-4add-bbbc-9450e65cd9eb">

## Settings
The debugger has a few configuration options:
* **Browser**: The browser that will be used for running the Hubs session.
* **Delete browser profile**: The add-on will create a browser profile separated to your local browser profile. The profile stores things like settings, cookies, local storage, etc. You can delete the profile if you want to completely remove the profile.
* **Override executable path**: In some operating systems selenium might have trouble finding the browser executable. In case you find issues with it, you can manually specify the path to the browser executable.

## Uninstalling dependencies
If you experience any selenium issues running the scene debugger you can try to remove the dependencies. The *force* option will completely remove the dependency folder when uninstalling.

# Using the scene debugger
## Session status
The first panel in the scene debugger indicates the status of the debugging session. The possible states are:
- **Waiting for room**: The browser session has not yet been created
- **Entering the room**: The session has been opened, but the user is not yet in the room. You won't be able to update the scene in this state.
- **Waiting for sign in**: You are int he room, but you are not yet signed in the Hubs session. This will limit the debugging types, and you'll only be able to spawn objects, but not to update the room scene.
- **In room**: You are in the room and the user is signed in. In this state, you will be able to update the room scene or spawn objects in the scene.

<img width="389" alt="Screenshot 2023-12-18 at 14 03 15" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/6c1e2c89-5394-44f1-8de1-e365a4a04e99">
<img width="397" alt="Screenshot 2023-12-18 at 14 12 43" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/d4c1e8ab-82f3-44d9-8a9f-5df415e95f55">
<img width="393" alt="Screenshot 2023-12-18 at 14 04 14" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/cd018571-45fa-4387-8332-ac2e6527b9d9">
<img width="389" alt="Screenshot 2023-12-18 at 14 03 54" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/e392dae5-ba6f-4c06-aae2-b80d4dcf8c2e">

## Adding instances
The first thing that you need to run a debugger session is to add a Hubs instance. By default, the Demo Hubs instance is added, but you might want to add/remove your own set of personal Hubs instances using the add/remove buttons. The instance URL has to point to the landing page of your instance, and it can be:
- **Local instance**: This is usually Hubs client instance running in localhost or a full Hubs stack run using [Hubs Compose](https://github.com/Hubs-Foundation/hubs-compose/). It's usually reached at [https://hubs.local:8080](https://hubs.local:8080)
- **Community Edition instance**: A Hubs instance you own.  See the [Beginner's Guide](https://docs.hubsfoundation.org/beginners-guide-to-CE.html) for instructions.
- **Community Co-Op instance**: A public Hubs Community Edition instance run by one or more people in the community; see the [co-op-ce-instances-board](https://discord.com/channels/498741086295031808/1249936099334295654) on the Hubs Discord to find some (USE AT OWN RISK).
- **Other**: Any other instance type or a compatible instance type using the same code base.

<img width="399" alt="Screenshot 2023-12-18 at 14 18 34" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/a1f61396-3336-41d4-8185-438a8d7d9465">

## Adding rooms
You can add save rooms URLs using the rooms panel. Clicking on the add button will add a new URL to the list that you can edit to add your room URL. When in a room, the add button will add the currently opened room URL to the list.

<img width="394" alt="Screenshot 2023-12-18 at 14 22 06" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/81d4ccf3-c117-47d6-a38e-fb42162cc0b7">

## Opening a room
To start debugging, you need to have a Hubs room opened. You can open a room in two different ways:
- **Create**: This will create a new room in the selected instance from the instances list.
- **Open**. This will open the currently selected room from the rooms list.

If a browser session does not currently exist, this will open a new browser windows and load the room URL. If the browser session already exists, it will load the room URL in the currently opened session.

<img width="399" alt="Screenshot 2023-12-18 at 14 18 34" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/35c913e5-9132-402e-a8bd-e2bfe11dfb9c">
<img width="394" alt="Screenshot 2023-12-18 at 14 22 06" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/5ec74fc1-a756-4336-a453-cdcc424bbd1a">

## Closing a session
You can close the currently opened browser session by clicking on the *Close* buttons.

## Room flags
The Hubs room will be opened using a set of flags that you can choose using the room flags panel.

<img width="394" alt="Screenshot 2023-12-18 at 14 43 18" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/156c7138-b85e-4d07-a109-2d501e6ae9fa">

The flags will only take effect when creating or opening a room and won't have any effect while a room is opened. On the left side of the panel you can see the flag that will be used in the next room load, while on the right side you can see the flags that are used in the currently opened room.

- **Use new loader**: This will make the opened room to use the new ECS based loader instead of the A-Frame based loader.
- **Show ECS debug panel**: The ECS debug panel is a side panel that shows the hierarchy of currently loaded entities in the scene. This is specially useful if you are using the new loader or if you are doing some custom client development.
- **Skip entry**: This flag will omit the entry setup modals that show up when joining a room and will take you straight into the room. You will have to at least go through the setup modal once before it works.
- **Allow scene update**: This flag enables the scene update in the room. If not checked, the current Blender scene will be spawned in the room as an object instead of replacing the current scene. The room scene update mode will only work if the user is signed in the room.

# Scene debugging
## Scene update mode
As mentioned before, there are two debugging modes:
- **Update scene**: The *Update scene* mode will be enabled when using the *Allow scene update* flag if the user is *signed in* the Hubs room. When in this mode the Hubs room scene will be replaced with the current Blender scene when clicking the update button.

<img width="394" alt="Screenshot 2023-12-18 at 14 37 06" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/775264d2-fbf2-40c0-8957-4b6c01c3830f">

- **Spawn as object**: When in object spawning mode the current Blender scene will be spawned as an object in the Hubs room as if you would be drag&dropping it in the room. This relies on the room permissions so make sure that the Spawn object permission is granted for the user, otherwise it won't work.

<img width="396" alt="Screenshot 2023-12-18 at 14 37 57" src="https://github.com/Hubs-Foundation/hubs-blender-exporter/assets/837184/aff0d83b-1434-455b-9f60-74493a36d58d">