Welcome to the godot-scene-manager wiki!

# Introduction

This repository stores a Godot plugin which adds extra options to adds extra options to the limited SceneTree methods for changing scenes. The main feature is to set properties for the next scene from the previous scene. To be able to use this functionality, there is the SceneManager autoload with some methods.

```gdscript
SceneManager.change_scene_to_file("your_tscn_path", {
    my_next_scene_property = "a value",
})
```

The previous code loads the scene and sets the property `my_next_scene_property` with the value `"a value"`. In the same way, you can offer a `PackedScene` with the following alternative code:

```gdscript
SceneManager.change_scene_to_packed(your_packed_scene, {
    my_next_scene_property = "a value",
})
```

If you need to reload a scene, you can use:

```gdscript
SceneManager.reload_current_scene({
    my_next_scene_property = "a value",
})
```

# Background Loading

I saw the possibility of loading a `PackedScene` in the background using ResourceLoader.load_threaded_request, so I wanted to take advantage of this in case you work with very large scenes (at least I haven't gotten to something like that yet). But I've seen people wanting this, so I've tried to add it, as well as putting in a custom loading screen. In principle, the loading screen is unique, you cannot choose several in a simple way, it can produce errors. I've played several games, and I don't usually see different loading screens, so I'll leave it at that for now.

That said, it only makes sense for the method `SceneManager.change_scene_to_file`, which has the optional argument called `min_duration`. It indicates the minimum loading scene time. I think this is reasonable because it makes no sense to see the loading screen as a flash. Example:

```gdscript
SceneManager.change_scene_to_file("your_tscn_path", {}, 0.5, {
    loading_screen_property = "a value"
})
```

In this case, the loading screen has a minimum time of 0.5 seconds. It has a minimum time of 0.5 seconds. If the PackedScene takes longer, it will last longer, but if it is loaded earlier, it will wait until this time has elapsed.

While writing this wiki, it has occurred to me that you cannot pass properties to the loading screen. Therefore it could be an optional argument after the minimum time. It will not be entered if the minimum time is not changed. You can also observe a fourth argument. It works the same as the second 'properties' argument but this is passed to the loading screen.

## Custom loading screen

You can extend LoadingScreenBase to create your amazing loading screen. You must override methods to change the behavior.

# Applications

When is this plugin useful? Maybe I can think about more things later, for now I have the following in mind:

- You have a map where your player moves and you did other amazing scene for your battle. Maybe your map scene has the data to load the battle scene, therefore you pass the data as an initial variable in the battle scene. This way, in your root node script, you handle that data in your `_ready` method.