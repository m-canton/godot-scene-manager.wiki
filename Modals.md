**Work in progress: Code is not updated yet.**

# Backdrop

`SceneManagerBackdrop` is a custom Control class to add a child control to show and hide like a modal. If the first child is not your modal node, it won't work because `get_child(0)` is used to get the node.