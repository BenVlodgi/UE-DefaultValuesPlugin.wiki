## Connect & Support
Join the [Dream Seed Discord](https://discord.gg/fn77ZPA) to ask questions about my Unreal Engine Content.

## Download
- [GitHub](https://github.com/BenVlodgi/UE-DefaultValuesPlugin/releases)
- [Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/en-US/product/default-values)

## About

Lightweight library provides default value node for use in Blueprints.

Use defaults to simplify your blueprint code and write code that is more clearly intentional.

By specifying that you want to use the default value for a parameter, you communicate to the future reader of the code that you want to use the default value instead of a pin being disconnected by accident.

- Default Value node provides the unset value for the connected type.
- Also includes Default Scale node which provides simple access to (1, 1, 1).


![Preview Nodes V2 short](https://user-images.githubusercontent.com/1462374/160649140-19da03e5-2914-4afa-ba4b-c80c15e13014.png)

## Usage Examples
![Useage 1](https://user-images.githubusercontent.com/1462374/159129070-67764fb5-1f47-4ae3-9f7a-43e0bce0755b.png)
![Useage 2](https://user-images.githubusercontent.com/1462374/159129074-3d663e54-e60d-454f-98c3-9b1ee24440ae.png)
![Useage 3](https://user-images.githubusercontent.com/1462374/159129507-062c419c-2fd3-424a-bd32-b69476eabaa2.png)

## Implementation
This is the code for the `Default` macro. It's well-documented, and fairly simple in concept. You're welcome to copy the node elements into your own project instead of installing the plugin.
![Implementation](https://user-images.githubusercontent.com/1462374/161754749-4fe96c2e-c6d9-4d20-8cd7-d4aae6a0d186.png)



