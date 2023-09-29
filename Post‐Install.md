## 👀 What is This?
This page contains a few things you can do after installing Actually Optimized to get better performance, better stability, etc. Some mods are already configured well enough to get improvements, so this guide will not include information about those. 

## Other Resources.

- [Nvidium](https://modrinth.com/mod/nvidium) is a replacement rendering backend for sodium that uses nvidia only opengl extensions to increase fps by a significant amount. To use it, you need an nvidia 16+ series GPU. This mod is also incompatible with Iris when using shaders and will disable itself. The only reason this mod is not in the modpack is because not everyone has a Nvidia GPU

- [No Chat Reports](https://modrinth.com/mod/no-chat-reports) is a mod strips cryptographic signatures that since 1.19 are attached to every message sent in the chat. Removing them makes it impossible to track and associate your chat messages with your Minecraft and Microsoft account. I won't add this to AO as this is not a optimization mod.

- [Noxesium](https://modrinth.com/mod/noxesium) is a client-side mod that adds various features, bugfixes and performance improvements for specific situtations not covered by other optimization mods. The mod is developed by Noxcrew and contains certain features specifically intended to improve the experience on the MCC Island server and for participants of the MC Championship event.

- [VulkanMod](https://modrinth.com/mod/vulkanmod) is a Minecraft mod that replaces Minecraft's OpenGL renderer with an optimized renderer that uses Vulkan API. **Warning!** You must have a GPU that supports Vulkan, for this mod to work. Some people report it performing better than Sodium on their hardware, and for some it's worse, so I advice you to try it and see. _Also, I am currently planning on making a modpack that uses [VulkanMod](https://modrinth.com/mod/vulkanmod) to optimize minecraft, but first I have to finish [Actually Optimized](https://modrinth.com/modpack/actually-optimised)._

## What video settings should I use?
By default, Actually Optimized does not change any of Minecraft's quality/graphics settings. Most people will do this already. If you haven't though, you should. This all depends on your system, so choose what works well for you. But if you don't know how here is a walktrough to the video settings. 

<details>
<summary>General Options</summary>

it's not done yet!

</details>


<details>
<summary>Quality Options</summary>

it's not done yet!

</details>

## [Optimized Java runtime and JVM flags](https://github.com/strxightz/actually-optimized/wiki/Post%E2%80%90Install#optimized-java-runtime-and-jvm-flags)
> **Warning!** This part of the post-install is meant for advanced users only! If you don't understand how to do this, then you should ignore this and stick with what you have now. I will not offer support for setting this up.

For your JVM, I recommend the use of [GraalVM](https://www.graalvm.org/). It's the one I personally use and I have not had issues with it. After installing, in whatever your launcher you are using, set your Java runtime. After this, you should set your Java flags. You can get good flags from this very detailed [repository](https://github.com/brucethemoose/Minecraft-Performance-Flags-Benchmarks) which also includes information about which JVM distribution you should choose, and more. These flags are a great improvement over the defaults.

For beginners, I recommend you install [Hone](https://hone.gg/), then go to the Games Tab and click on Minecraft. You should see a button saying _Apply This Tweak_ click on it. By doing this Hone will automatically install GraalVM and get the best JVM Flags for you. Hone has many more tweaks, you can enable them if you know what you are doing.