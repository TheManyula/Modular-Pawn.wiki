As a programmer, you should always follow certain guidelines to make your code as readable and maintainable as possible. This way you make sure that other programmers looking at your code have a fairly easy time figuring out the in's and out's of your program. Here is a list of best practices you should follow.

- If a module needs to access the external API (functions with the `stock` keyword) of another module it must be included. Do this for EVERY module. The built-in include guard takes care of redundant inclusion for you if you're using sampctl.
- Access your data both inside the module itself as well as from other modules via your internal API. This allows your changes to take effect on all areas of the gamemode by only applying the changes in one single place instead of all of them.
- Use camelCase for your internal API and PascalCase for your external API.
- Use variable and function prefixes to avoid duplicate names, like `Mod1_SomeFunction(...)`.
- Constants/defines for module-internal use should only be defined inside of the module. For global constants/defines, use the `config/const.pwn` or the build configuration found in your `pawn.json`.