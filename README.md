# SuperWolf Case — Store Simulation Prototype

A Unity case study for SuperWolf: a store prototype with state-machine driven characters.

## About
Built as a case study. It shows a player who carries and places products on shelves while pedestrians walk through the scene along waypoints.

## What's inside
- Character state machine (`IState`, `IdleState`, `WalkingState`, `CarryingIdleState`, `TransportWalkingState`)
- Shelf logic (`ShelfProductPlacement`, `ShelfTransport`) and carrying (`PlayerInteraction`)
- Pedestrians that follow waypoints (`PedestrianSpawner`, `Waypoint`, `WaypointNavigator`, `CharacterNavigationController`)
- Unity Input System (`PlayerControls`, `InputManager`) and a Cinemachine POV camera

## Tech
- Unity 2021.3.36f1
- C#
- State pattern, NavMesh, Input System, Cinemachine

## Run it
Open the project folder with Unity **2021.3.36f1** (Unity Hub → *Add project from disk*), then open the main scene in `Assets/Scenes` and press Play.

---
Part of my work as a Unity / game developer · [Portfolio](https://ozgurboruzanci.github.io) · [GitHub](https://github.com/OzgurBoruzanci) · [LinkedIn](https://www.linkedin.com/in/%C3%B6zg%C3%BCr-boruzanc%C4%B1-188005226/)
