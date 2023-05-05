### Thu May 4, 9:35 PM

I've been working for a nonprofit game studio for the past year (almost), and some of my responsibilities now encompass a bit more than my know-how of game development that I relied on like a crutch for the past few years. ALSO, I need to deepen my understanding of algorithms of data structures, and studying game development and graphics sounded more fun than leet code.

These are namely, procedural generation techniques, and perhaps AI. The purpose of this repository is to document my exploration of the basics of cg (again, when the pressure of performance in courses is gone and far), and my travels deeper into the territories that lay beyond. I also intend to use ChatGPT to aid my in my learning process, as an experiment to see how much faster learning can be with it.

I start with the first exercise from [the graphics codex](https://graphicscodex.com/projects/cubes/index.html#warmup), but instead of all that custom engine nonsense, I'll rely on a tool that I know a bit better (at least, I like to think) which is Unity. Unity has a wrapper on OpenGL which allows generating graphics with it. I'll be using that to do the exercises in the graphics codex aforementioned. Skipping the OpenGL stuff, I got started with a basic scene in a few minutes.

The first order of the journey is... to create a scene of primitive geometry using primitive graphics drawing calls. I already feel like quitting.

- This is the page for the OpenGL in Unity (GL) API: [GL](https://docs.unity3d.com/ScriptReference/GL.html)
- There's also the much higher level Draw mesh API: [Draw API](https://docs.unity3d.com/ScriptReference/Graphics.DrawMesh.html)
- And the Command Buffer which is weird: [Command Buffer](https://docs.unity3d.com/ScriptReference/Rendering.CommandBuffer.html)

If one combined that with the C# Hot Reloading asset from the asset store, then life becomes much easier... as dealing with stuff in runtime without leaving playmode can be. No need to recompile - just rewrite code while Unity is playing the changes: [C# Hot Reloading Asset](https://assetstore.unity.com/packages/tools/utilities/hot-reload-edit-code-without-compiling-250972)


